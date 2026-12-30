# 11. Database Design

## 11.1 Choice of Database

PostgreSQL was chosen over a NoSQL store because the core entities — users, donors, hospitals, blood banks, requests, donations, and inventory — have well-defined relationships and the system depends on transactional integrity (for example, matching a request to a unit must atomically reserve the unit and update the request, or roll back entirely). A relational database with proper foreign keys and transactions is a better fit than a document store here.

Where schema flexibility is needed — such as the varying pre-screening answers or notification payloads — a `JSONB` column is used on the relevant table rather than introducing a second database, keeping the system on a single relational store.

## 11.2 Entity-Relationship Diagram

![LifeLink entity-relationship diagram](diagrams/er-diagram.png)

The diagram shows the tables of the system and how they relate, generated from the foreign keys in the data dictionary below. Every account, whatever its role, is a row in `users`; a donor, hospital, blood bank, NGO, or admin has a matching profile row that links back to `users`. Blood requests flow from `hospitals` to `blood_banks` (bank matches) and `donors` (donor responses), leading to `donations`, `test_results`, and stock in `inventory` / `blood_stock_units`. The same data as it appears in the application code is shown in the class diagram in section 10.1.

## 11.3 Data Dictionary

All identifiers are integer primary keys (`int(8)`, auto-increment). Timestamps are stored in UTC. Shaded/added fields from the corrected schema are included.

### 11.3.1 `users`

All registered accounts across every role (login identity).

| Field name | Datatype | Constraint |
|---|---|---|
| user_id | int(8) | PK (Auto Increment) |
| full_name | varchar(100) | NOT NULL |
| email | varchar(50) | NOT NULL, UNIQUE |
| phone | varchar(15) | NOT NULL, UNIQUE |
| password_hash | varchar(255) | NOT NULL |
| role | enum | NOT NULL |
| account_status | enum | DEFAULT 'ACTIVE' |
| is_verified | boolean | DEFAULT 'FALSE' |
| created_at | datetime | DEFAULT current time |
| updated_at | datetime | NULL |

### 11.3.2 `donors`

Donor profile, blood group, eligibility, and location details.

| Field name | Datatype | Constraint |
|---|---|---|
| donor_id | int(8) | PK |
| user_id | int(8) | FK → users(id), UNIQUE, NOT NULL |
| blood_group | enum | NOT NULL |
| date_of_birth | date | NOT NULL |
| weight | decimal(5,2) | NOT NULL |
| gender | varchar(10) | NULL |
| address | varchar(255) | NULL |
| city | varchar(30) | NOT NULL |
| state | varchar(30) | NOT NULL |
| pincode | varchar(10) | NULL |
| latitude | decimal(10,7) | NULL |
| longitude | decimal(10,7) | NULL |
| availability_status | enum | DEFAULT 'Available' |
| last_don_date | date | NULL |
| is_deferred | boolean | DEFAULT FALSE |
| created_at | datetime | DEFAULT current time |

### 11.3.3 `admin`

Administrator accounts linked to a user login.

| Field name | Datatype | Constraint |
|---|---|---|
| admin_id | int(8) | PK (Auto Increment) |
| user_id | int(8) | FK (users - user_id) |
| admin_level | varchar(30) | DEFAULT 'Standard' |
| created_at | datetime | DEFAULT current time |

### 11.3.4 `hospitals`

Hospital facilities that raise blood requests.

| Field name | Datatype | Constraint |
|---|---|---|
| hospital_id | int(8) | PK (Auto Increment) |
| user_id | int(8) | FK (users - id) |
| hospital_name | varchar(150) | NOT NULL |
| licence_no | varchar(50) | NOT NULL, UNIQUE |
| address | varchar(255) | NOT NULL |
| city | varchar(30) | NOT NULL |
| state | varchar(30) | NOT NULL |
| pincode | varchar(10) | NULL |
| latitude | decimal(10,7) | NULL |
| longitude | decimal(10,7) | NULL |
| verification_status | enum | DEFAULT 'Pending' |
| created_at | datetime | DEFAULT current time |

### 11.3.5 `blood_banks`

Blood banks that hold stock and run tests.

| Field name | Datatype | Constraint |
|---|---|---|
| bank_id | int(8) | PK (Auto Increment) |
| user_id | int(8) | FK (user_id) |
| bank_name | varchar(150) | NOT NULL |
| licence_no | varchar(50) | NOT NULL, UNIQUE |
| address | varchar(255) | NOT NULL |
| city | varchar(30) | NOT NULL |
| state | varchar(30) | NOT NULL |
| pincode | varchar(10) | NULL |
| latitude | decimal(10,7) | NULL |
| longitude | decimal(10,7) | NULL |
| verifi_status | enum | DEFAULT 'Pending' |
| created_at | datetime | DEFAULT current time |

### 11.3.6 `ngos`

Non-profit organisations that run donation camps.

| Field name | Datatype | Constraint |
|---|---|---|
| ngo_id | int(8) | PK |
| user_id | int(8) | FK |
| ngo_name | varchar(150) | NOT NULL |
| registration_no | varchar(50) | NOT NULL, UNIQUE |
| contact_person | varchar(100) | NOT NULL |
| address | varchar(255) | NOT NULL |
| city | varchar(30) | NOT NULL |
| state | varchar(30) | NOT NULL |
| verifi_status | enum | DEFAULT 'Pending' |
| created_at | datetime | DEFAULT current time |

### 11.3.7 `institution_documents`

Licence/identity documents uploaded for verification.

| Field name | Datatype | Constraint |
|---|---|---|
| docum_id | int(8) | PK |
| user_id | int(8) | FK (user_id) |
| doc_type | varchar(50) | NOT NULL |
| doc_path | varchar(500) | NOT NULL |
| verif_status | enum | DEFAULT 'Pending' |
| reviewed_by | int(8) | FK → (admin_id), NULL |
| review_remark | varchar(500) | NULL |
| uploaded_at | datetime | DEFAULT current time |
| reviewed_at | datetime | NULL |

### 11.3.8 `donor_screenings`

Pre-screening answers submitted after a donor accepts a request.

| Field name | Datatype | Constraint |
|---|---|---|
| screening_id | int(8) | PK (Auto Increment) |
| donor_id | int(8) | FK (user_id) |
| screening_date | datetime | DEFAULT current time |
| illness_declared | boolean | DEFAULT FALSE |
| medication_declared | boolean | DEFAULT FALSE |
| recent_tattoo_declared | boolean | DEFAULT FALSE |
| other_health_declaration | varchar(500) | NULL |
| screening_status | enum | DEFAULT 'Pending' |
| reviewed_by | int(8) | FK → bank_id |
| reason | varchar(500) | NULL |
| remarks | varchar(500) | NULL |

### 11.3.9 `blood_requests`

Blood requests raised by hospitals (emergency or normal).

| Field name | Datatype | Constraint |
|---|---|---|
| request_id | int(8) | PK (Auto Increment) |
| hospital_id | int(8) | FK → hospitals |
| blood_group | enum | NOT NULL |
| units_required | int(3) | NOT NULL |
| request_type | enum | NOT NULL |
| required_by | datetime | NOT NULL |
| request_reason | varchar(500) | NOT NULL |
| priority | enum | DEFAULT 'Normal' |
| status | enum | DEFAULT 'Pending' |
| delivery_add | varchar(255) | NOT NULL |
| latitude | decimal(10,7) | NULL |
| longitude | decimal(10,7) | NULL |
| created_at | datetime | DEFAULT current time |
| updated_at | datetime | NULL |

### 11.3.10 `request_bank_matches`

Requests routed to blood banks and their match state.

| Field name | Datatype | Constraint |
|---|---|---|
| match_id | int(8) | PK |
| request_id | int(8) | FK |
| bank_id | int(8) | FK |
| attempt_order | int(3) | NOT NULL |
| distance_km | decimal(8,2) | NULL |
| units_reserved | int(3) | DEFAULT 0 |
| match_status | enum | DEFAULT 'Pending' |
| matched_at | datetime | NULL |
| remarks | varchar(255) | NULL |

*Example of stored output from table 11:*

| bank_result_id | match_id | final_result | units_supplied | result_date | result_remarks |
|---|---|---|---|---|---|
| 1 | 1 | Supplied | 2 | 2026-12-04 12:00 | Both units sent |
| 2 | 2 | Not Supplied | 0 | 2026-12-10 12:00 | Stock not available |
| 3 | 3 | Supplied | 1 | 2026-12-15 10:00 | NULL |

### 11.3.11 `bank_match_results`

The stored outcome of each bank match (supplied / not supplied).

| Field name | Datatype | Constraint |
|---|---|---|
| bank_result_id | int(8) | PK (Auto Increment) |
| match_id | int(8) | FK → request_bank_matches, UNIQUE, NOT NULL |
| final_result | enum ('Supplied', 'Not Supplied') | NOT NULL |
| units_supplied | int(3) | DEFAULT 0 |
| result_date | datetime | DEFAULT current time |
| result_remarks | varchar(255) | NULL |

### 11.3.12 `donor_request_response`

Donor responses to requests routed to donors.

| Field name | Datatype | Constraint |
|---|---|---|
| response_id | int(8) | PK |
| request_id | int(8) | FK |
| donor_id | int(8) | FK |
| response_status | enum | DEFAULT 'Pending' |
| invited_at | datetime | DEFAULT current time |
| responded_at | datetime | NULL |
| scheduled_date | datetime | NULL |
| remarks | varchar(255) | NULL |

*Example of stored output from table 12:*

| donor_result_id | response_id | final_result | result_date | result_remarks |
|---|---|---|---|---|
| 1 | 1 | Donated | 2026-12-02 10:30 | NULL |
| 2 | 2 | Not Donated | 2026-12-02 18:00 | Donor did not come |
| 3 | 3 | Donated | 2026-12-08 10:30 | NULL |

### 11.3.13 `donor_response_results`

The stored outcome of each donor response (donated / not).

| Field name | Datatype | Constraint |
|---|---|---|
| donor_result_id | int(8) | PK (Auto Increment) |
| response_id | int(8) | FK → donor_request_response, UNIQUE, NOT NULL |
| final_result | enum ('Donated', 'Not Donated') | NOT NULL |
| result_date | datetime | DEFAULT current time |
| result_remarks | varchar(255) | NULL |

### 11.3.14 `donations`

Recorded donations linking a donor to a request/camp.

| Field name | Datatype | Constraint |
|---|---|---|
| donation_id | int(8) | PK |
| donor_id | int(8) | FK → donors, NOT NULL |
| camp_id | int(8) | FK → donation_camps, NULL |
| request_id | int(8) | FK → blood_requests, NULL |
| blood_group | enum | NOT NULL |
| units | decimal(4,2) | NOT NULL |
| donation_date | datetime | NOT NULL |
| donation_status | enum | DEFAULT 'Pending' |
| created_at | datetime | DEFAULT current time |

### 11.3.15 `test_results`

Test outcome and report data for each donation.

| Field name | Datatype | Constraint |
|---|---|---|
| test_id | int(8) | PK |
| donation_id | int(8) | FK, NOT NULL, UNIQUE |
| test_result | enum | NOT NULL |
| tested_at | datetime | NOT NULL |
| tested_by | int(8) | FK → bank_id, NOT NULL |
| remarks | varchar(500) | NULL |
| release_approved | boolean | DEFAULT FALSE |

### 11.3.16 `inventory`

Current stock level per blood group at a bank.

| Field name | Datatype | Constraint |
|---|---|---|
| stock_id | int(8) | PK |
| bank_id | int(8) | FK |
| blood_group | enum | NOT NULL |
| units_available | decimal(7,2) | DEFAULT 0 |
| min_threshold | decimal(7,2) | DEFAULT 0 |
| max_threshold | decimal(7,2) | NULL |
| last_updated | datetime | Timestamp |

### 11.3.17 `inventory_transactions`

Stock movements and expiry management entries.

| Field name | Datatype | Constraint |
|---|---|---|
| transaction_id | int(8) | PK |
| stock_id | int(8) | FK |
| donation_id | int(8) | FK |
| request_id | int(8) | FK |
| transaction_type | enum | NOT NULL |
| units_changed | decimal(7,2) | NOT NULL |
| balance_after | decimal(7,2) | NOT NULL |
| transaction_date | datetime | DEFAULT current timestamp |
| remarks | varchar(255) | NULL |

### 11.3.18 `donation_camps`

Camps organised by NGOs, with area and target groups.

| Field name | Datatype | Constraint |
|---|---|---|
| camp_id | int(8) | PK |
| ngo_id | int(8) | FK |
| bank_id | int(8) | FK |
| camp_name | varchar(150) | NOT NULL |
| camp_date | datetime | NOT NULL |
| venue | varchar(255) | NOT NULL |
| city | varchar(100) | NOT NULL |
| state | varchar(100) | NOT NULL |
| latitude | decimal(10,7) | NULL |
| longitude | decimal(10,7) | NULL |
| available_slots | smallint | NOT NULL |
| camp_status | enum | DEFAULT 'Scheduled' |
| created_at | datetime | DEFAULT current timestamp |

### 11.3.19 `camp_registrations`

Donor registrations for a camp.

| Field name | Datatype | Constraint |
|---|---|---|
| registration_id | int(8) | PK |
| camp_id | int(8) | FK |
| donor_id | int(8) | FK |
| slot_time | datetime | NOT NULL |
| registration_status | enum | DEFAULT 'Registered' |
| registered_at | datetime | DEFAULT current timestamp |

### 11.3.20 `notifications`

System notifications sent to users.

| Field name | Datatype | Constraint |
|---|---|---|
| notifi_id | int(8) | PK |
| user_id | int(8) | FK |
| request_id | int(8) | FK |
| camp_id | int(8) | FK |
| notification_type | enum | NOT NULL |
| title | varchar(150) | NOT NULL |
| message | varchar(1000) | NOT NULL |
| notification_status | enum | DEFAULT 'Sent' |
| created_at | datetime | DEFAULT current timestamp |
| read_at | datetime | NULL |

### 11.3.21 `conversations`

Masked conversations between parties.

| Field name | Datatype | Constraint |
|---|---|---|
| con_id | int(8) | PK |
| request_id | int(8) | FK |
| created_by | int(8) | FK |
| conv_status | enum | DEFAULT 'Active' |
| created_at | datetime | DEFAULT current timestamp |
| closed_at | datetime | NULL |

### 11.3.22 `messages`

Messages inside a masked conversation.

| Field name | Datatype | Constraint |
|---|---|---|
| message_id | int(8) | PK |
| conversation_id | int(8) | FK |
| sender_id | int(8) | FK |
| message_text | varchar(2000) | NOT NULL |
| sent_at | datetime | DEFAULT current timestamp |
| message_status | enum | DEFAULT 'Sent' |

### 11.3.23 `admin_audit_logs`

Audit trail of administrator actions.

| Field name | Datatype | Constraint |
|---|---|---|
| log_id | int(8) | PK |
| admin_id | int(8) | FK |
| action_type | varchar(80) | NOT NULL |
| target_type | varchar(50) | NOT NULL |
| target_id | int(8) | NULL |
| description | varchar(500) | NULL |
| ip_address | varchar(45) | NULL |
| created_at | datetime | DEFAULT current timestamp |

### 11.3.24 `abuse_reports`

Reports of abuse/misuse for moderation.

| Field name | Datatype | Constraint |
|---|---|---|
| report_id | int(8) | PK |
| reported_by | int(8) | FK |
| reported_user_id | int(8) | FK |
| report_reason | varchar(100) | NOT NULL |
| report_description | varchar(1000) | NOT NULL |
| report_status | enum | DEFAULT 'Pending' |
| handled_by | int(8) | FK |
| admin_remark | varchar(500) | NULL |
| created_at | datetime | DEFAULT current timestamp |
| resolved_at | datetime | NULL |

### 11.3.25 `conversation_participants`

Participants of each masked conversation.

| Field name | Datatype | Constraint |
|---|---|---|
| participant_id | int(8) | PK |
| conversation_id | int(8) | FK |
| user_id | int(8) | FK |
| joined_at | datetime | DEFAULT current timestamp |
| participant_status | enum | DEFAULT 'Active' |

### 11.3.26 `blood_stock_units`

Individual blood units with expiry tracking.

| Field name | Datatype | Constraint |
|---|---|---|
| blood_unit_id | int(8) | PK |
| donation_id | int(8) | FK |
| bank_id | int(8) | FK |
| blood_group | enum | NOT NULL |
| component_type | varchar(30) | NOT NULL |
| collection_date | datetime | NOT NULL |
| expiry_date | datetime | NOT NULL |
| unit_status | enum | DEFAULT 'Pending' |
| created_at | datetime | DEFAULT current timestamp |

## 11.4 Relationships and Constraints

| Parent table | Child table | Relationship | Foreign key on child |
|---|---|---|---|
| `admin` | `admin_audit_logs` | One to many | `admin_audit_logs.admin_id` |
| `blood_banks` | `blood_stock_units` | One to many | `blood_stock_units.bank_id` |
| `blood_banks` | `donation_camps` | One to many | `donation_camps.bank_id` |
| `blood_banks` | `inventory` | One to many | `inventory.bank_id` |
| `blood_banks` | `request_bank_matches` | One to many | `request_bank_matches.bank_id` |
| `blood_requests` | `conversations` | One to many | `conversations.request_id` |
| `blood_requests` | `donations` | One to many | `donations.request_id` |
| `blood_requests` | `donor_request_response` | One to many | `donor_request_response.request_id` |
| `blood_requests` | `inventory_transactions` | One to many | `inventory_transactions.request_id` |
| `blood_requests` | `notifications` | One to many | `notifications.request_id` |
| `blood_requests` | `request_bank_matches` | One to many | `request_bank_matches.request_id` |
| `donation_camps` | `camp_registrations` | One to many | `camp_registrations.camp_id` |
| `donation_camps` | `donations` | One to many | `donations.camp_id` |
| `donation_camps` | `notifications` | One to many | `notifications.camp_id` |
| `donations` | `blood_stock_units` | One to many | `blood_stock_units.donation_id` |
| `donations` | `inventory_transactions` | One to many | `inventory_transactions.donation_id` |
| `donations` | `test_results` | One to many | `test_results.donation_id` |
| `donor_request_response` | `donor_response_results` | One to many | `donor_response_results.response_id` |
| `donors` | `camp_registrations` | One to many | `camp_registrations.donor_id` |
| `donors` | `donations` | One to many | `donations.donor_id` |
| `donors` | `donor_request_response` | One to many | `donor_request_response.donor_id` |
| `donors` | `donor_screenings` | One to many | `donor_screenings.donor_id` |
| `hospitals` | `blood_requests` | One to many | `blood_requests.hospital_id` |
| `inventory` | `inventory_transactions` | One to many | `inventory_transactions.stock_id` |
| `ngos` | `donation_camps` | One to many | `donation_camps.ngo_id` |
| `request_bank_matches` | `bank_match_results` | One to many | `bank_match_results.match_id` |
| `users` | `admin` | One to many | `admin.user_id` |
| `users` | `blood_banks` | One to many | `blood_banks.user_id` |
| `users` | `conversation_participants` | One to many | `conversation_participants.user_id` |
| `users` | `donors` | One to many | `donors.user_id` |
| `users` | `hospitals` | One to many | `hospitals.user_id` |
| `users` | `institution_documents` | One to many | `institution_documents.user_id` |
| `users` | `ngos` | One to many | `ngos.user_id` |
| `users` | `notifications` | One to many | `notifications.user_id` |

## 11.5 Indexes

| Index | Purpose |
|---|---|
| `users(email)` UNIQUE | Fast login lookup and no duplicate accounts |
| `donors(blood_group, city)` | Match requests to donors by group and area |
| `blood_requests(status, created_at)` | Dashboards and routing of active requests |
| `blood_requests(hospital_id)` | A hospital's own requests |
| `request_bank_matches(request_id)` | Load the banks matched to a request |
| `donor_request_response(request_id)` | Load the donors matched to a request |
| `inventory(bank_id, blood_group)` | Stock lookups and low-stock checks |
| `blood_stock_units(bank_id, expiry_date)` | Expiry management |
| `notifications(user_id, status)` | A user's unread notifications |

## 11.6 Notes on Key Design Choices

- **Separate profile tables per role (`donors`, `hospitals`, `blood_banks`, `ngos`, `admin`) linked to `users`** — every login is a `users` row, and the role-specific fields live in the matching profile table, so a single login model serves all five roles.
- **Request outcomes stored in dedicated result tables (`bank_match_results`, `donor_response_results`)** — the match/response tables record *who was contacted*, while the result tables record *what finally happened*, keeping the routing history separate from the outcome.
- **`donations` keeps `donation_id`, `donor_id`, `camp_id`, `request_id` and drops `bank_id`** — a donation is tied to the donor, the request, and (if applicable) the camp; the bank is reached through the request/inventory, so a direct `bank_id` was removed to avoid redundancy.
- **`blood_stock_units` with an expiry date** — stock is tracked per unit so that expiry can be managed and expired units removed from availability.
- **Masked conversations (`conversations`, `messages`, `conversation_participants`)** — personal phone numbers are never exposed; parties communicate through masked conversations (section 7.7.3).
- **Documents in `institution_documents`** — licence and identity files are referenced here and are visible only to the administrator for verification.
