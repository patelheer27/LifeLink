# 7. Features of the System

## 7.1 Donor Features

| Feature | Description |
|---|---|
| Registration and login | Create an account with phone (OTP) verification and an identity document; log in with username and password; sessions stay active through automatic token refresh |
| Matched requests | See only the blood requests that match the donor's blood group and location |
| Accept and FIFO queue | Accept a request and join a first-come-first-served queue |
| Pre-screening | Fill a short screening form after accepting; eligibility is checked (AI-assisted) and confirmed before donating |
| Cancellation limit | Cancel an accepted request if needed; repeated cancellations lead to a temporary block (after three) |
| Donation report | Receive the tested report through the app, email, and dashboard |
| Camps | See nearby donation camps, register, and receive a certificate afterwards |
| Side menu | Quick access to details, past donations, last/updated report, notifications, and support |
| Masked contact | Contact the hospital or blood bank without exposing a personal phone number |

## 7.2 Hospital Features

| Feature | Description |
|---|---|
| Registration and approval | Register the facility with a licence document; the account becomes active once an administrator approves it |
| Raise requests | Raise emergency or normal blood requests with blood group, units, patient/ward, and required-by time |
| Intelligent routing | Emergency requests go to tested bank stock only; normal requests reach nearby donors first, then banks |
| Find blood | Search nearby tested blood-bank stock for a group |
| Request tracking | Track each request's status (received, seen, response) and confirm receipt of units |
| Masked contact | Contact a donor or bank through masked numbers |

## 7.3 Blood Bank Features

| Feature | Description |
|---|---|
| Registration and approval | Register with a licence document; active once an administrator approves it |
| Inventory management | View and update stock by blood group, with every change recorded as a transaction |
| Low-stock alerts | Automatically alert NGOs and nearby donors when a group falls below its safe threshold |
| Respond to requests | See requests routed to the bank and reserve or decline stock |
| Donation and testing | Record a donation, enter the test outcome, and send the report to the donor and hospital |
| Own requests | Raise the bank's own restock request, handled within the bank network |
| Analytics dashboard | See donation and testing activity and stock-by-group charts at a glance |
| Bank reports | View the bank's own donation and inventory reports |

## 7.4 NGO Features

| Feature | Description |
|---|---|
| Registration and approval | Register with a licence document; active once an administrator approves it |
| Organise camps | Plan donation camps by area and blood-group demand, with date and venue |
| Notify donors | Notify donors in the area ahead of a camp |
| Registrations | See which donors have registered for a camp |
| Certificates | Generate and send donation certificates to donors |
| Coordination | Coordinate with partner blood banks and respond to low-stock alerts |

## 7.5 Administrator Features

| Feature | Description |
|---|---|
| Organisation verification | Review pending hospitals, blood banks, and NGOs, view their licences/documents, and approve or reject them |
| Platform-wide oversight | View all requests and activity across the platform |
| User management | Manage donors and organisations, including blocking and unblocking |
| Moderation | Review abuse reports and moderate activity |
| Dashboard | See requests, donations, pending approvals, and shortages at a glance |
| MIS reports | Generate request-fulfilment, donation, inventory/shortage, and organisation reports (section 13) |

## 7.6 Platform Features

| Feature | Description |
|---|---|
| Intelligent request routing | Emergency to banks only; normal to nearby donors first, then banks |
| First-come-first-served queue | Accepted donors are served in order |
| Double-allocation prevention | A unit is reserved inside a database transaction when a request is matched |
| Cancellation control | Repeated cancellations lead to a temporary block (after three) to protect patients |
| Number masking | Parties contact each other without exposing personal phone numbers |
| Role-based access | Every screen and API endpoint is limited to the roles allowed to use it |
| Consistent error handling | Every API error uses the same structure with a code and a readable message |
| Web and mobile | A responsive web app for organisations and admin, and a mobile app for donors |

## 7.7 Security Features

### 7.7.1 Authentication & Authorization

- Passwords hashed with `bcrypt` (cost factor 12), never stored or logged in plaintext.
- Donor sign-up requires phone-number verification by OTP before the account is usable.
- JWT access tokens expire in 15 minutes; refresh tokens (7 days) are stored in `httpOnly` + `Secure` cookies rather than `localStorage`, to reduce XSS exposure.
- Role-based access control enforced at the middleware level (`donor` / `hospital` / `blood_bank` / `ngo` / `admin`), and resource-ownership checks (e.g. a hospital can only view its own requests) are enforced in the controller layer, not assumed from the role alone.

### 7.7.2 Input Validation

- All request bodies validated with `zod` schemas before reaching controller logic; invalid input returns `400` with a field-level error, never a raw stack trace.
- Uploaded documents (identity and licence files) are validated against an allowed file-type list and a size limit before storage.
- Pre-screening input is range-checked (required answers present, age/weight within sensible bounds) before it reaches the model.

### 7.7.3 Data Protection

- All database queries use parameterized statements (placeholders such as `$1` in the `pg` driver) — no raw string-concatenated SQL, so standard SQL injection vectors are closed.
- User-submitted text fields are sanitized before storage and escaped on render to prevent stored XSS.
- Sensitive health and personal data is minimised; identity and licence documents are stored privately and are visible only to the administrator for verification.
- Personal phone numbers are never exposed between parties — contact goes through masked numbers.

### 7.7.4 Secrets Handling

- `.env` file (database URL, JWT signing secret, Twilio credentials, Maps API key) is git-ignored; `.env.example` in the repo lists required variable names without values.
- OTP verification and masked-contact callbacks are confirmed server-side against the SMS provider — status is never trusted from an unverified request or a client-side callback.

### 7.7.5 AI/ML Component

- The pre-screening endpoint is donor-only and validates input (required answers present, numeric values range-checked) before it reaches the model.
- The training data contains only anonymised screening answers, with no identifying personal data, and donor input is not stored for retraining in this version.
- No external AI API or API key is involved; the model runs in-process from a committed JSON file, so there is no prompt-injection surface and no third-party data sharing.
- The result is advisory only — a human makes the final decision, and every low-confidence case is routed to manual review.

### 7.7.6 Known security gaps

- No rate limiting is currently implemented on the auth and OTP endpoints (login/register/verify-otp), which would be a priority addition before any real deployment — see section 14.4 (14-CONCLUSION-AND-FUTURE-SCOPE.md).
- CSRF protection is not separately implemented; mitigated partially by the API being token-based (not cookie-session-based) for state-changing requests, aside from the refresh-token cookie.
- Fine-grained audit logging of who viewed which uploaded document is limited; expanding the audit trail is listed as future work.
