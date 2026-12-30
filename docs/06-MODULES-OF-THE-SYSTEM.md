# 6. Modules of the System

## 6.1 Module Overview

LifeLink is divided into ten modules. Each module groups related functions, API endpoints, and database tables.

| # | Module | Main users | Main tables |
|---|---|---|---|
| 6.3 | Authentication and Authorization | All | `users` |
| 6.4 | Registration and Verification | Hospital, Blood Bank, NGO, Donor, Admin | `hospitals`, `blood_banks`, `ngos`, `donors`, `institution_documents` |
| 6.5 | Blood Request Management | Hospital | `blood_requests` |
| 6.6 | Matching and Routing | Hospital, Blood Bank, Donor | `request_bank_matches`, `bank_match_results`, `donor_request_response`, `donor_response_results` |
| 6.7 | Donation and Testing | Donor, Blood Bank | `donor_screenings`, `donations`, `test_results` |
| 6.8 | Inventory Management | Blood Bank | `blood_stock_units`, `inventory_transactions` |
| 6.9 | Camp and NGO Management | NGO, Donor | `donation_camps`, `camp_registrations` |
| 6.10 | Notifications and Messaging | All | `notifications`, `conversations`, `messages`, `conversation_participants` |
| 6.11 | Reporting (MIS) | Admin, Blood Bank, NGO | Reads from several tables |
| 6.12 | Pre-Screening Eligibility (machine learning) | Donor | None (model file) |

## 6.2 API Conventions

- **Base URL:** `http://localhost:5000/api/v1`
- **Authentication:** `Authorization: Bearer <access_token>` on every endpoint except those marked *Public*.
- **Machine-readable specification:** `openapi.yaml` (OpenAPI 3.0).
- **Errors** use the same structure on every endpoint:

```json
{ "error": { "code": "NO_STOCK_NEARBY", "message": "No tested O- units are available within 10 km" } }
```

## 6.3 Authentication and Authorization Module

**Purpose:** register users, verify their identity, and make sure each user can only reach what their role allows.

**Users:** All roles

**Tables used:** `users`

**Key functions**

- Register as a donor (mobile app) or as an organisation — hospital, blood bank, or NGO (an organisation registration also creates the organisation in the *pending* state, section 6.4)
- Administrator accounts are created directly with credentials; administrators do not self-register
- Log in and receive a short-lived access token plus a refresh token (sent as an httpOnly cookie, section 7.5.1)
- Refresh an expired access token without logging in again
- Enforce role-based access on every protected endpoint

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/auth/register` | Register as a donor or an organisation | Public |
| POST | `/auth/verify-otp` | Verify the donor's phone number with the OTP sent at sign-up | Public |
| POST | `/auth/login` | Returns an access token and sets the refresh-token cookie | Public |
| POST | `/auth/refresh` | Exchange the refresh-token cookie for a new access token | Public |

## 6.4 Registration and Verification Module

**Purpose:** control which organisations may operate on the platform, and confirm that donors are genuine.

**Users:** Hospital, Blood Bank, NGO, Donor, Admin

**Tables used:** `hospitals`, `blood_banks`, `ngos`, `donors`, `institution_documents`, `users`

**Key functions**

- An organisation (hospital, blood bank, or NGO) registers through `POST /auth/register` (section 6.3), uploads a licence/registration document, and starts in the *pending* state
- A donor completes registration with OTP phone verification and an identity-document upload
- The administrator lists pending organisations, views their documents, and approves or rejects each one; only approved organisations can use the platform

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/donors/documents` | Upload the donor's identity document | Donor |
| POST | `/organisations/documents` | Upload an organisation's licence/registration document | Hospital, Blood Bank, NGO |
| GET | `/admin/organisations/pending` | List organisations awaiting approval | Admin |
| GET | `/admin/organisations/:id/documents` | View an organisation's uploaded documents | Admin |
| PATCH | `/admin/organisations/:id/approve` | Approve or reject an organisation | Admin |

## 6.5 Blood Request Management Module

**Purpose:** let hospitals raise blood requests and track them to fulfilment.

**Users:** Hospital

**Tables used:** `blood_requests`

**Key functions**

- Raise a request of one of two types: **emergency** or **normal (planned)**, with blood group, units, patient/ward, and required-by time
- List and view the hospital's own requests with their current status
- Confirm receipt of collected units

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/hospital/requests` | Raise a blood request (emergency or normal) | Hospital |
| GET | `/hospital/requests` | List the hospital's requests; supports `?status=` and `?type=` | Hospital |
| GET | `/hospital/requests/:id` | Request detail with status timeline | Hospital (owner) |
| PATCH | `/hospital/requests/:id/confirm-receipt` | Confirm that units were received | Hospital (owner) |

**Example: raising a blood request (Blood Request Management module)**

**Request**

```http
POST /api/v1/hospital/requests
Authorization: Bearer <token>
Content-Type: application/json

{ "blood_group": "O-", "units": 2, "type": "emergency", "ward": "ICU-4", "required_by": "2026-12-30T12:00:00Z" }
```

**Response `201`**

```json
{
  "id": "a3f1e9...",
  "type": "emergency",
  "status": "received",
  "routing": "bank_only",
  "blood_group": "O-",
  "units": 2
}
```

## 6.6 Matching and Routing Module

**Purpose:** route a request to the right source and manage the responses, so the correct blood reaches the patient as fast as possible.

**Users:** Hospital (indirectly), Blood Bank, Donor

**Tables used:** `request_bank_matches`, `bank_match_results`, `donor_request_response`, `donor_response_results`, `blood_requests`

**Key functions**

- Route a request by type: an **emergency** request goes to tested blood-bank stock only; a **normal** request reaches nearby eligible donors first (by location and blood group) and falls back to blood banks if unfilled
- Let donors see the requests matched to them, accept or cancel, and enforce a first-come-first-served (FIFO) queue
- Let blood banks see requests routed to them and reserve or decline stock
- Limit repeated cancellations (a temporary block after three) to protect hospitals and patients

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/donor/requests` | List requests matched to the logged-in donor | Donor |
| POST | `/donor/requests/:id/accept` | Accept a matched request (enters the FIFO queue) | Donor |
| POST | `/donor/requests/:id/cancel` | Cancel an accepted request | Donor |
| GET | `/bank/requests` | List requests routed to the blood bank; supports `?status=` | Blood Bank |
| PATCH | `/bank/requests/:id/respond` | Reserve stock for, or decline, a request | Blood Bank |
| GET | `/hospital/requests/:id/matches` | See which banks/donors responded to a request | Hospital (owner) |

## 6.7 Donation and Testing Module

**Purpose:** take an accepted donor from pre-screening through donation and testing, and deliver the result to the donor and hospital.

**Users:** Donor, Blood Bank

**Tables used:** `donor_screenings`, `donations`, `test_results`, `blood_requests`

**Key functions**

- After accepting a request, the donor completes a pre-screening form; the eligibility check (section 6.12) decides whether to proceed or send the case for manual review
- The blood bank records the donation (volume collected) once the donor arrives
- The blood bank records the test outcome and releases or discards the unit, then sends the report to the donor and the hospital

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/donor/requests/:id/screening` | Submit the pre-screening form (returns an eligibility result) | Donor |
| POST | `/bank/donations` | Record a completed donation | Blood Bank |
| PATCH | `/bank/donations/:id/result` | Record the test outcome and send the report to donor and hospital | Blood Bank |
| GET | `/donor/reports` | List the donor's own donation/test reports | Donor |

## 6.8 Inventory Management Module

**Purpose:** keep each blood bank's stock accurate and raise alerts before a shortage becomes critical.

**Users:** Blood Bank

**Tables used:** `blood_stock_units`, `inventory_transactions`

**Key functions**

- View and update stock levels by blood group, each change recorded as a transaction
- Automatically flag a blood group that falls below its safe threshold and alert NGOs and nearby donors (section 6.10)
- Raise the blood bank's own restock request, handled within the bank network

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/bank/inventory` | List stock levels by blood group | Blood Bank |
| PATCH | `/bank/inventory/:group` | Update the stock of one blood group | Blood Bank |
| POST | `/bank/alerts` | Generate a low-stock alert to NGOs and donors | Blood Bank |
| POST | `/bank/requests/new` | Raise the bank's own restock request | Blood Bank |

## 6.9 Camp and NGO Management Module

**Purpose:** help NGOs plan donation camps with real demand data and reward donors.

**Users:** NGO, Donor

**Tables used:** `donation_camps`, `camp_registrations`

**Key functions**

- Organise a camp by area and blood-group demand, with date and venue; notify donors in the area
- Let donors register for a camp
- Generate and send donation certificates to donors after a camp

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/ngo/camps` | Create a camp (area, date, target blood groups) | NGO |
| GET | `/ngo/camps` | List the NGO's camps | NGO |
| GET | `/donor/camps` | List nearby upcoming camps | Donor |
| POST | `/donor/camps/:id/register` | Register for a camp | Donor |
| POST | `/ngo/certificates` | Generate a donor certificate | NGO |

## 6.10 Notifications and Messaging Module

**Purpose:** keep every party informed and let them contact each other without exposing personal phone numbers.

**Users:** All roles

**Tables used:** `notifications`, `conversations`, `messages`, `conversation_participants`

**Key functions**

- Deliver notifications (request matched, request accepted, low-stock alert, camp announcement, report ready)
- Allow masked contact between a donor and a hospital or blood bank, so personal numbers stay hidden (section 7.5)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/notifications` | List the current user's notifications | All |
| PATCH | `/notifications/:id/read` | Mark a notification as read | All |
| GET | `/conversations` | List the user's masked conversations | Donor, Hospital, Blood Bank |
| POST | `/conversations/:id/messages` | Send a message in a masked conversation | Donor, Hospital, Blood Bank |

## 6.11 Reporting (MIS) Module

**Purpose:** give administrators and organisations summarised information for decision making; the report designs are in section 13.

**Users:** Admin, Blood Bank, NGO

**Tables used:** `blood_requests`, `donations`, `test_results`, `blood_stock_units`, `donation_camps`, `hospitals`, `blood_banks`, `ngos`, `donors`

**Key functions**

- Produce request-fulfilment, donation-activity, inventory/shortage, organisation-activity, and donor-activity reports
- Filter by date range, blood group, area, and organisation
- Export results as CSV

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/admin/reports/requests` | Request volume and fulfilment summary | Admin |
| GET | `/admin/reports/donations` | Donation activity summary | Admin |
| GET | `/admin/reports/inventory` | Inventory and shortage summary across banks | Admin |
| GET | `/admin/reports/organisations` | Organisation activity and approvals | Admin |
| GET | `/bank/reports/donations` | The bank's own donation and testing summary | Blood Bank |
| GET | `/ngo/reports/camps` | The NGO's own camp and registration summary | NGO |

## 6.12 Pre-Screening Eligibility Module (Machine Learning)

**Purpose:** when a donor fills the pre-screening form after accepting a request, predict whether the donor is likely eligible to donate safely, so staff can approve routine cases quickly and focus their attention on the cases that need a human decision.

**Users:** Donor (indirectly; staff act on the result)

**Tables used:** `donor_screenings` (the model itself runs on the submitted answers and profile features; the trained weights live in a model file)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/donor/requests/:id/screening` | Submit the pre-screening form and return an eligibility result | Donor |

**Example request and response**

```http
POST /api/v1/donor/requests/1042/screening
Authorization: Bearer <token>
Content-Type: application/json

{
  "feeling_well": true,
  "ate_in_last_4h": true,
  "alcohol_last_24h": false,
  "medication_today": false,
  "recent_illness": false,
  "days_since_last_donation": 120,
  "age": 30,
  "weight_kg": 68
}
```

```json
{
  "needs_review": false,
  "result": "eligible",
  "confidence": 0.93
}
```

When the confidence is below 0.5, `needs_review` is `true` and the case is routed to staff for a manual decision instead of auto-approving or auto-deferring. A missing required answer returns `400`.

> *Sample document note: the dataset details and metric values in this module are illustrative, not results from a real training run. Students must report their own real numbers.*

### 6.12.1 Overview

LifeLink includes one ML feature: **automatic pre-screening eligibility for donors**. After a donor accepts a request and answers the pre-screening questions, the system predicts whether the donor is likely **eligible** to donate or should be **deferred for review**, with a confidence score. The result only ever *assists* the decision; staff (or the donor's final confirmation step) make the real call, and any low-confidence case is sent to a human.

**Why this feature:** every donor who arrives must be screened for safety (their own and the recipient's). Doing this entirely by hand is slow and inconsistent, and a tired reviewer may wave through a borderline case. An automated first pass approves the clearly-fine cases quickly and flags the rest, without removing human oversight.

| Item | Detail |
|---|---|
| Task | Binary classification (eligible vs defer-for-review) |
| Input | Pre-screening answers plus simple profile features (age, weight, days since last donation) |
| Output | Eligibility result with a confidence score; low confidence is flagged for manual review |
| Model | Standardised numeric/boolean features + logistic regression |
| Training code | `ml/src/` and `ml/notebooks/` |
| Trained model file | `ml/models/screening_model.json` (about 1 MB, committed), copied to `backend/src/ml/` on export |
| Served by | The Express backend, endpoint `POST /donor/requests/:id/screening` (see the endpoint table above) |

The end-to-end pipeline is drawn in section 9.2 (`09-ARCHITECTURE-DIAGRAM.md`).

### 6.12.2 Dataset

| Item | Detail |
|---|---|
| Source | A public blood-donor screening / eligibility dataset. The exact link and licence are recorded in `ml/data/README.md`. |
| Raw size | 10,000 screening records |
| After cleaning | 8,400 records |
| Features used | Feeling well, ate recently, alcohol in last 24h, medication today, recent illness, recent tattoo/piercing, age, weight, gender, days since last donation |
| Labels | 2 classes: eligible, defer |
| Personal data | None. The dataset contains only anonymised screening answers and basic demographics, so there are no identifying privacy concerns for training. |

**Preprocessing**

1. Dropped records with missing answers to the core safety questions.
2. Mapped the source dataset's outcome field onto two classes: eligible and defer.
3. **Removed duplicate records before splitting**, so the same record cannot appear in both training and test data.
4. Standardised numeric features (age, weight, days since last donation) and encoded the boolean answers as 0/1.

**Class balance:** the classes are uneven — most records are eligible (about 78%) and the rest are defer. This is why the training setup uses class weighting and why evaluation reports macro-F1 and the recall of the defer class, not accuracy alone.

Only a small sample (`ml/data/sample.csv`, a few dozen rows) is committed. The full dataset is not stored in the repository; `ml/data/download.py` fetches it.

### 6.12.3 Model Choice and Justification

**Chosen: standardised features + logistic regression.**

| Option | What happened | Reason |
|---|---|---|
| Majority-class baseline | Tried | Floor to beat |
| Decision tree | Tried | Readable, but overfit without careful pruning |
| Linear SVM | Tried | Strong, but no native probabilities, and we need a confidence score for the review threshold |
| **Logistic regression** | **Chosen** | Near the best accuracy, gives usable probabilities, trains in seconds, and the whole model reduces to a small table of weights |
| Gradient-boosted trees | Considered, not used | Likely a little more accurate, but a much larger model and harder to run inside the Node backend for a small feature set |
| LLM API call | Considered, not used | Adds cost, latency, and an external dependency to a safety-critical check, and cannot be tested offline |

**The deciding factor was deployment.** The backend is a Node.js monolith (ADR-001 in section 9.3 (`09-ARCHITECTURE-DIAGRAM.md`)). Because logistic regression is just a set of feature means, scales, and weights, we export those to a JSON file and compute predictions in plain TypeScript. This keeps the system a single deployable service, with no Python runtime or separate ML service in production.

**Trade-off accepted:** a logistic-regression model captures only linear relationships between features and cannot reason about rare medical combinations, which is exactly why low-confidence cases are routed to a human. See section 14.4 (`14-CONCLUSION-AND-FUTURE-SCOPE.md`).

### 6.12.4 Training Setup

| Item | Detail |
|---|---|
| Split | 70% train / 15% validation / 15% test, stratified by label |
| Random seed | 42 everywhere (split and model) |
| Scaler | `StandardScaler` on numeric features; booleans passed through as 0/1 |
| Classifier | `LogisticRegression`: `C=1`, `class_weight="balanced"`, `max_iter=1000` |
| Tuning | `C` chosen on the validation set only |
| Test set | Used once, after all choices were final |

**To retrain**

```bash
cd ml
pip install -r requirements.txt
python src/train.py         # trains and writes metrics to models/metrics.json
python src/export_model.py  # writes models/screening_model.json and copies it to backend/src/ml/
```

### 6.12.5 Evaluation

All figures below are **illustrative sample values**.

**Model comparison (validation set)**

| Model | Accuracy | Macro-F1 |
|---|---|---|
| Majority class (baseline) | 0.78 | 0.44 |
| Decision tree | 0.88 | 0.83 |
| Linear SVM | 0.91 | 0.87 |
| **Logistic regression (chosen)** | **0.91** | **0.88** |

**Final result (held-out test set)**

| Metric | Value |
|---|---|
| Accuracy | 0.91 |
| Macro-F1 | 0.88 |
| **Recall (defer class)** | **0.90** |

**Recall on the "defer" class is the metric that matches the product.** Wrongly marking an ineligible donor as eligible is the costly mistake, so the model is tuned to catch as many defer cases as possible; the review threshold then sends anything uncertain to a human.

**Metrics were chosen deliberately:** accuracy alone would flatter the model because most donors are eligible, so macro-F1 and defer-class recall are reported alongside it.

**Error analysis**

- **Hardest cases:** borderline records where only one mild risk answer is set (for example, recent minor illness but otherwise fine), which are genuinely ambiguous and support routing low-confidence cases to staff.
- **Most common confusion:** marking a true "defer" as "eligible" when the risk factor is subtle; this is minimised by the balanced class weighting and the review threshold.
- **Confidence check:** on validation data, predictions with confidence of 0.5 or more were correct about 95% of the time. Below 0.5 the API flags `needs_review` and the case goes to a human instead of being auto-decided.

### 6.12.6 Reproducibility

- Library versions are pinned in `ml/requirements.txt` (scikit-learn, pandas, numpy).
- All random seeds are fixed (42), so rerunning `train.py` reproduces the same metrics.
- `notebooks/01-exploration.ipynb` runs top to bottom without edits and shows the class distribution, feature statistics, and the confusion matrix.
- `models/metrics.json` stores the exact figures reported in this document.
- **Python and TypeScript parity test:** because training happens in Python but inference runs in Node, a backend Jest test checks that the TypeScript predictions match the Python model's prediction on 200 held-out records. This guards against the two feature pipelines drifting apart. See section 14.3 (`14-CONCLUSION-AND-FUTURE-SCOPE.md`).

### 6.12.7 Integration and Notes

- The export step copies the model into `backend/src/ml/`, so the backend deploys on its own without the `ml/` folder. The backend loads `screening_model.json` **once at startup**; a prediction takes a few milliseconds.
- Input is validated before it reaches the model: the core safety answers are required and numeric values are range-checked (see section 7.5 (`07-FEATURES-OF-THE-SYSTEM.md`)).
- The result is advisory: it is stored with the screening record, but a human makes the final decision, and every low-confidence case is sent for manual review.
- Staff decisions are **not** logged for retraining in this version. Using them as feedback to improve the model is listed as future work in section 14.5 (`14-CONCLUSION-AND-FUTURE-SCOPE.md`).
