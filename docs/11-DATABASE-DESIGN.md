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

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| user_id | int(8) | PK (Auto Increment) | ID of the associated user account |
| full_name | varchar(100) | NOT NULL | Full name of the user |
| email | varchar(50) | NOT NULL, UNIQUE | Email address used for login |
| phone | varchar(15) | NOT NULL, UNIQUE | Contact number of the user |
| password_hash | varchar(255) | NOT NULL | Securely hashed password used for authentication |
| role | enum | NOT NULL | Role assigned to the user in the LifeLink platform |
| account_status | enum | DEFAULT 'ACTIVE' | Current status of the user account |
| is_verified | boolean | DEFAULT 'FALSE' | Indicates whether the account has been verified |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |
| updated_at | datetime | NULL | Date and time when the record was last updated |

### 11.3.2 `donors`

Donor profile, blood group, eligibility, and location details.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| donor_id | int(8) | PK | ID of the donor associated with this record |
| user_id | int(8) | FK → users(id), UNIQUE, NOT NULL | ID of the associated user account |
| blood_group | enum | NOT NULL | Blood group associated with the record |
| date_of_birth | date | NOT NULL | Donor's date of birth |
| weight | decimal(5,2) | NOT NULL | Donor's weight in kilograms |
| gender | varchar(10) | NULL | Donor's gender information, if provided |
| address | varchar(255) | NULL | Complete address of the user or institution |
| city | varchar(30) | NOT NULL | City of the donor or institution |
| state | varchar(30) | NOT NULL | State of the donor or institution |
| pincode | varchar(10) | NULL | Postal code of the address |
| latitude | decimal(10,7) | NULL | Latitude used for location-based matching |
| longitude | decimal(10,7) | NULL | Longitude used for location-based matching |
| availability_status | enum | DEFAULT 'Available' | Indicates whether the donor is available for matching |
| last_don_date | date | NULL | Date of the donor's most recent blood donation |
| is_deferred | boolean | DEFAULT FALSE | Indicates whether the donor is currently deferred from donation |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |

### 11.3.3 `admin`

Administrator accounts linked to a user login.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| admin_id | int(8) | PK (Auto Increment) | Administrator performing the activity |
| user_id | int(8) | FK (users - user_id) | ID of the associated user account |
| admin_level | varchar(30) | DEFAULT 'Standard' | Access level assigned to the administrator |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |

### 11.3.4 `hospitals`

Hospital facilities that raise blood requests.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| hospital_id | int(8) | PK (Auto Increment) | ID of the hospital raising or linked to the request |
| user_id | int(8) | FK (users - id) | ID of the associated user account |
| hospital_name | varchar(150) | NOT NULL | Registered name of the hospital |
| licence_no | varchar(50) | NOT NULL, UNIQUE | Official licence number of the institution |
| address | varchar(255) | NOT NULL | Complete address of the user or institution |
| city | varchar(30) | NOT NULL | City of the donor or institution |
| state | varchar(30) | NOT NULL | State of the donor or institution |
| pincode | varchar(10) | NULL | Postal code of the address |
| latitude | decimal(10,7) | NULL | Latitude used for location-based matching |
| longitude | decimal(10,7) | NULL | Longitude used for location-based matching |
| verification_status | enum | DEFAULT 'Pending' | Current verification status of the institution |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |

### 11.3.5 `blood_banks`

Blood banks that hold stock and run tests.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| bank_id | int(8) | PK (Auto Increment) | ID of the blood bank associated with this record |
| user_id | int(8) | FK (user_id) | ID of the associated user account |
| bank_name | varchar(150) | NOT NULL | Registered name of the blood bank |
| licence_no | varchar(50) | NOT NULL, UNIQUE | Official licence number of the institution |
| address | varchar(255) | NOT NULL | Complete address of the user or institution |
| city | varchar(30) | NOT NULL | City of the donor or institution |
| state | varchar(30) | NOT NULL | State of the donor or institution |
| pincode | varchar(10) | NULL | Postal code of the address |
| latitude | decimal(10,7) | NULL | Latitude used for location-based matching |
| longitude | decimal(10,7) | NULL | Longitude used for location-based matching |
| verifi_status | enum | DEFAULT 'Pending' | Current verification status of the blood bank |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |

### 11.3.6 `ngos`

Non-profit organisations that run donation camps.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| ngo_id | int(8) | PK | ID of the NGO associated with the camp |
| user_id | int(8) | FK | ID of the associated user account |
| ngo_name | varchar(150) | NOT NULL | Registered name of the NGO |
| registration_no | varchar(50) | NOT NULL, UNIQUE | Official registration number of the NGO |
| contact_person | varchar(100) | NOT NULL | Name of the NGO contact person |
| address | varchar(255) | NOT NULL | Complete address of the user or institution |
| city | varchar(30) | NOT NULL | City of the donor or institution |
| state | varchar(30) | NOT NULL | State of the donor or institution |
| verifi_status | enum | DEFAULT 'Pending' | Current verification status of the NGO |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |

### 11.3.7 `institution_documents`

Licence/identity documents uploaded for verification.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| docum_id | int(8) | PK | Unique ID of the uploaded institution document |
| user_id | int(8) | FK (user_id) | ID of the associated user account |
| doc_type | varchar(50) | NOT NULL | Category of document submitted for verification |
| doc_path | varchar(500) | NOT NULL | Stored location or secure reference of the uploaded document |
| verif_status | enum | DEFAULT 'Pending' | Current verification status of the submitted document or institution |
| reviewed_by | int(8) | FK → (admin_id), NULL | ID of the administrator or bank reviewer |
| review_remark | varchar(500) | NULL | Reason or comments recorded during document review |
| uploaded_at | datetime | DEFAULT current time | Date and time when the document was uploaded |
| reviewed_at | datetime | NULL | Date and time when the document was reviewed |

### 11.3.8 `donor_screenings`

Pre-screening answers submitted after a donor accepts a request.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| screening_id | int(8) | PK (Auto Increment) | Unique ID of the donor screening record |
| donor_id | int(8) | FK (user_id) | ID of the donor associated with this record |
| screening_date | datetime | DEFAULT current time | Date and time when donor screening was completed |
| illness_declared | boolean | DEFAULT FALSE | Indicates whether the donor declared a relevant illness |
| medication_declared | boolean | DEFAULT FALSE | Indicates whether the donor declared medication use |
| recent_tattoo_declared | boolean | DEFAULT FALSE | Indicates whether the donor declared recent tattooing |
| other_health_declaration | varchar(500) | NULL | Other health information declared by the donor |
| screening_status | enum | DEFAULT 'Pending' | Current outcome or status of the donor screening |
| reviewed_by | int(8) | FK → bank_id | ID of the administrator or bank reviewer |
| reason | varchar(500) | NULL | Reason recorded for the screening or decision |
| remarks | varchar(500) | NULL | Additional notes or observations |

### 11.3.9 `blood_requests`

Blood requests raised by hospitals (emergency or normal).

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| request_id | int(8) | PK (Auto Increment) | ID of the related blood request |
| hospital_id | int(8) | FK → hospitals | ID of the hospital raising or linked to the request |
| blood_group | enum | NOT NULL | Blood group associated with the record |
| units_required | int(3) | NOT NULL | Total number of blood units requested by the hospital |
| request_type | enum | NOT NULL | Indicates whether the request is urgent or planned |
| required_by | datetime | NOT NULL | Date and time by which the blood is required |
| request_reason | varchar(500) | NOT NULL | Reason provided for the blood requirement |
| priority | enum | DEFAULT 'Normal' | Priority level assigned to the blood request |
| status | enum | DEFAULT 'Pending' | Current status of the blood request or related process |
| delivery_add | varchar(255) | NOT NULL | Address where the requested blood is to be delivered or collected |
| latitude | decimal(10,7) | NULL | Latitude used for location-based matching |
| longitude | decimal(10,7) | NULL | Longitude used for location-based matching |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |
| updated_at | datetime | NULL | Date and time when the record was last updated |

### 11.3.10 `request_bank_matches`

Requests routed to blood banks and their match state.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| match_id | int(8) | PK | ID of the related bank matching record |
| request_id | int(8) | FK | ID of the related blood request |
| bank_id | int(8) | FK | ID of the blood bank associated with this record |
| attempt_order | int(3) | NOT NULL | Sequence in which the bank is contacted for a request |
| distance_km | decimal(8,2) | NULL | Distance between the hospital and the blood bank in kilometres |
| units_reserved | int(3) | DEFAULT 0 | Number of units reserved from the blood bank |
| match_status | enum | DEFAULT 'Pending' | Current status of the bank matching attempt |
| matched_at | datetime | NULL | Date and time when the bank matching attempt was made |
| remarks | varchar(255) | NULL | Additional notes or observations |

*Example of stored output from table 11:*

| bank_result_id | match_id | final_result | units_supplied | result_date | result_remarks |
|---|---|---|---|---|---|
| 1 | 1 | Supplied | 2 | 2026-12-04 12:00 | Both units sent |
| 2 | 2 | Not Supplied | 0 | 2026-12-10 12:00 | Stock not available |
| 3 | 3 | Supplied | 1 | 2026-12-15 10:00 | NULL |

### 11.3.11 `bank_match_results`

The stored outcome of each bank match (supplied / not supplied).

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| bank_result_id | int(8) | PK (Auto Increment) | Unique ID of the bank matching result |
| match_id | int(8) | FK → request_bank_matches, UNIQUE, NOT NULL | ID of the related bank matching record |
| final_result | enum ('Supplied', 'Not Supplied') | NOT NULL | Final outcome of the matching or response process |
| units_supplied | int(3) | DEFAULT 0 | Number of blood units supplied by the bank |
| result_date | datetime | DEFAULT current time | Date and time when the final result was recorded |
| result_remarks | varchar(255) | NULL | Additional details about the final result |

### 11.3.12 `donor_request_response`

Donor responses to requests routed to donors.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| response_id | int(8) | PK | ID of the related donor response |
| request_id | int(8) | FK | ID of the related blood request |
| donor_id | int(8) | FK | ID of the donor associated with this record |
| response_status | enum | DEFAULT 'Pending' | Current status of the donor's response to an invitation |
| invited_at | datetime | DEFAULT current time | Date and time when the donor was invited |
| responded_at | datetime | NULL | Date and time when the donor responded |
| scheduled_date | datetime | NULL | Proposed date and time for the donation |
| remarks | varchar(255) | NULL | Additional notes or observations |

*Example of stored output from table 12:*

| donor_result_id | response_id | final_result | result_date | result_remarks |
|---|---|---|---|---|
| 1 | 1 | Donated | 2026-12-02 10:30 | NULL |
| 2 | 2 | Not Donated | 2026-12-02 18:00 | Donor did not come |
| 3 | 3 | Donated | 2026-12-08 10:30 | NULL |

### 11.3.13 `donor_response_results`

The stored outcome of each donor response (donated / not).

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| donor_result_id | int(8) | PK (Auto Increment) | Unique ID of the donor response result |
| response_id | int(8) | FK → donor_request_response, UNIQUE, NOT NULL | ID of the related donor response |
| final_result | enum ('Donated', 'Not Donated') | NOT NULL | Final outcome of the matching or response process |
| result_date | datetime | DEFAULT current time | Date and time when the final result was recorded |
| result_remarks | varchar(255) | NULL | Additional details about the final result |

### 11.3.14 `donations`

Recorded donations linking a donor to a request/camp.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| donation_id | int(8) | PK | Donation from which the unit originated |
| donor_id | int(8) | FK → donors, NOT NULL | ID of the donor associated with this record |
| camp_id | int(8) | FK → donation_camps, NULL | ID of the related donation camp |
| request_id | int(8) | FK → blood_requests, NULL | ID of the related blood request |
| blood_group | enum | NOT NULL | Blood group associated with the record |
| units | decimal(4,2) | NOT NULL | Quantity of blood donated, measured in units |
| donation_date | datetime | NOT NULL | Date and time when the blood donation took place |
| donation_status | enum | DEFAULT 'Pending' | Current status of the donation record |
| created_at | datetime | DEFAULT current time | Date and time when the record was created |

### 11.3.15 `test_results`

Test outcome and report data for each donation.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| test_id | int(8) | PK | Unique ID of the blood test record |
| donation_id | int(8) | FK, NOT NULL, UNIQUE | Donation from which the unit originated |
| test_result | enum | NOT NULL | Outcome of the donated blood testing |
| tested_at | datetime | NOT NULL | Date and time when the donated blood was tested |
| tested_by | int(8) | FK → bank_id, NOT NULL | ID of the blood bank responsible for testing |
| remarks | varchar(500) | NULL | Additional notes or observations |
| release_approved | boolean | DEFAULT FALSE | Indicates whether the tested donation is approved for release |

### 11.3.16 `inventory`

Current stock level per blood group at a bank.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| stock_id | int(8) | PK | ID of the inventory record affected by the transaction |
| bank_id | int(8) | FK | ID of the blood bank associated with this record |
| blood_group | enum | NOT NULL | Blood group associated with the record |
| units_available | decimal(7,2) | DEFAULT 0 | Quantity of tested blood currently available in stock |
| min_threshold | decimal(7,2) | DEFAULT 0 | Minimum stock level used to trigger low-stock alerts |
| max_threshold | decimal(7,2) | NULL | Maximum stock level used for stock monitoring |
| last_updated | datetime | Timestamp | Date and time when the inventory was last updated |

### 11.3.17 `inventory_transactions`

Stock movements and expiry management entries.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| transaction_id | int(8) | PK | Unique ID of the inventory transaction |
| stock_id | int(8) | FK | ID of the inventory record affected by the transaction |
| donation_id | int(8) | FK | Donation from which the unit originated |
| request_id | int(8) | FK | ID of the related blood request |
| transaction_type | enum | NOT NULL | Type of stock movement or adjustment |
| units_changed | decimal(7,2) | NOT NULL | Quantity of blood stock added, reserved, issued or adjusted |
| balance_after | decimal(7,2) | NOT NULL | Available stock balance after the transaction |
| transaction_date | datetime | DEFAULT current timestamp | Date and time when the stock movement occurred |
| remarks | varchar(255) | NULL | Additional notes or observations |

### 11.3.18 `donation_camps`

Camps organised by NGOs, with area and target groups.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| camp_id | int(8) | PK | ID of the related donation camp |
| ngo_id | int(8) | FK | ID of the NGO associated with the camp |
| bank_id | int(8) | FK | ID of the blood bank associated with this record |
| camp_name | varchar(150) | NOT NULL | Name of the blood donation camp |
| camp_date | datetime | NOT NULL | Scheduled date and time of the donation camp |
| venue | varchar(255) | NOT NULL | Address or venue where the camp will be organised |
| city | varchar(100) | NOT NULL | City of the donor or institution |
| state | varchar(100) | NOT NULL | State of the donor or institution |
| latitude | decimal(10,7) | NULL | Latitude used for location-based matching |
| longitude | decimal(10,7) | NULL | Longitude used for location-based matching |
| available_slots | smallint | NOT NULL | Number of donor slots available at the camp |
| camp_status | enum | DEFAULT 'Scheduled' | Current status of the donation camp |
| created_at | datetime | DEFAULT current timestamp | Date and time when the record was created |

### 11.3.19 `camp_registrations`

Donor registrations for a camp.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| registration_id | int(8) | PK | Unique ID of the camp registration |
| camp_id | int(8) | FK | ID of the related donation camp |
| donor_id | int(8) | FK | ID of the donor associated with this record |
| slot_time | datetime | NOT NULL | Date and time slot selected by the donor |
| registration_status | enum | DEFAULT 'Registered' | Current status of the camp registration |
| registered_at | datetime | DEFAULT current timestamp | Date and time when the donor registered for the camp |

### 11.3.20 `notifications`

System notifications sent to users.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| notifi_id | int(8) | PK | Unique ID of the notification |
| user_id | int(8) | FK | ID of the associated user account |
| request_id | int(8) | FK | ID of the related blood request |
| camp_id | int(8) | FK | ID of the related donation camp |
| notification_type | enum | NOT NULL | Category of notification sent to the user |
| title | varchar(150) | NOT NULL | Short heading displayed in the notification |
| message | varchar(1000) | NOT NULL | Notification content shown to the user |
| notification_status | enum | DEFAULT 'Sent' | Current sending or delivery status of the notification |
| created_at | datetime | DEFAULT current timestamp | Date and time when the record was created |
| read_at | datetime | NULL | Date and time when the notification was read |

### 11.3.21 `conversations`

Masked conversations between parties.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| con_id | int(8) | PK | Unique ID of the conversation |
| request_id | int(8) | FK | ID of the related blood request |
| created_by | int(8) | FK | ID of the user who created the conversation |
| conv_status | enum | DEFAULT 'Active' | Current status of the conversation |
| created_at | datetime | DEFAULT current timestamp | Date and time when the record was created |
| closed_at | datetime | NULL | Date and time when the conversation was closed |

### 11.3.22 `messages`

Messages inside a masked conversation.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| message_id | int(8) | PK | Unique ID of the message |
| conversation_id | int(8) | FK | Unique ID of the conversation |
| sender_id | int(8) | FK | ID of the user who sent the message |
| message_text | varchar(2000) | NOT NULL | Content of the message sent in the conversation |
| sent_at | datetime | DEFAULT current timestamp | Message sending date and time |
| message_status | enum | DEFAULT 'Sent' | Current delivery or sending status of the message |

### 11.3.23 `admin_audit_logs`

Audit trail of administrator actions.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| log_id | int(8) | PK | Unique ID of the admin audit log entry |
| admin_id | int(8) | FK | Administrator performing the activity |
| action_type | varchar(80) | NOT NULL | Type of action performed by the administrator |
| target_type | varchar(50) | NOT NULL | Type of record affected by the admin action |
| target_id | int(8) | NULL | ID of the record affected by the admin action |
| description | varchar(500) | NULL | Details of the activity |
| ip_address | varchar(45) | NULL | IP address from which the action was performed |
| created_at | datetime | DEFAULT current timestamp | Date and time when the record was created |

### 11.3.24 `abuse_reports`

Reports of abuse/misuse for moderation.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| report_id | int(8) | PK | Unique ID of the abuse report |
| reported_by | int(8) | FK | ID of the user who submitted the report |
| reported_user_id | int(8) | FK | ID of the user being reported |
| report_reason | varchar(100) | NOT NULL | Category or reason for submitting the report |
| report_description | varchar(1000) | NOT NULL | Detailed explanation of the reported issue |
| report_status | enum | DEFAULT 'Pending' | Current review status of the abuse report |
| handled_by | int(8) | FK | ID of the administrator handling the report |
| admin_remark | varchar(500) | NULL | Remarks entered by the administrator |
| created_at | datetime | DEFAULT current timestamp | Date and time when the record was created |
| resolved_at | datetime | NULL | Date and time when the report was resolved |

### 11.3.25 `conversation_participants`

Participants of each masked conversation.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| participant_id | int(8) | PK | Unique participant record ID |
| conversation_id | int(8) | FK | Unique ID of the conversation |
| user_id | int(8) | FK | ID of the associated user account |
| joined_at | datetime | DEFAULT current timestamp | Date and time when the user joined the conversation |
| participant_status | enum | DEFAULT 'Active' | Current status of the conversation participant |

### 11.3.26 `blood_stock_units`

Individual blood units with expiry tracking.

| Field name | Datatype | Constraint | Description |
|---|---|---|---|
| blood_unit_id | int(8) | PK | Unique ID of the individual blood stock unit |
| donation_id | int(8) | FK | Donation from which the unit originated |
| bank_id | int(8) | FK | ID of the blood bank associated with this record |
| blood_group | enum | NOT NULL | Blood group associated with the record |
| component_type | varchar(30) | NOT NULL | Type of blood component stored in the unit |
| collection_date | datetime | NOT NULL | Date and time when the blood unit was collected |
| expiry_date | datetime | NOT NULL | Date after which the blood unit must not be used |
| unit_status | enum | DEFAULT 'Pending' | Current status of the individual blood unit |
| created_at | datetime | DEFAULT current timestamp | Date and time when the record was created |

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