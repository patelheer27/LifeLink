# 12. GUI Design (Wireframes)

## 12.1 Design Approach

The screens below are the wireframes of the main screens of each role, taken from the LifeLink design. They show layout, content, and behaviour rather than final visual styling. The interface follows these principles:

- **Familiar patterns:** donors use a mobile app with a bottom tab bar; hospitals, blood banks, NGOs, and admins use a web app with a top navigation bar and a left side menu.
- **One layout per role:** each role sees only the menu items and screens it is allowed to use (section 8).
- **Monochrome, information-first styling:** a black / white / grey palette keeps attention on the data (requests, stock, status), not decoration.
- **Clear feedback:** forms show validation inline, risky actions (such as cancelling a request) ask for confirmation, and masked contact is used instead of showing phone numbers.
- **Designed states:** screens show empty, low-stock, blocked, and no-match states, not only the "happy path".
- **Responsive:** the donor app is phone-sized; the web layouts reflow for smaller screens.

## 12.2 Screen Map

| # | Role | Screens |
|---|---|---|
| 12.3 | Donor (Mobile App) | Welcome, Log in, Create account (Step 1 of 3), Verify identity (Step 2 of 3), Verify number (Step 3 of 3), Create username and password, You're eligible, Home, Requests near you, Donation request, Book your slot, In-app chat, Notifications, My donations, Profile, Personal information, Home dashboard, Side menu, Pre-screening after accepting, Donation report, Cancel a request, Blocked after 3 cancels |
| 12.4 | Hospital (Web) | Sign in, Register hospital, Dashboard, Raise a blood request, Blood availability, My requests, Request #1042, Notifications, Settings |
| 12.5 | Blood Bank (Web) | Sign in, Register blood bank, Dashboard, Inventory, Reservations, Test results, Donor deferrals, Notifications, Settings, Raise our own request, Donation collection |
| 12.6 | NGO (Web) | Sign in, Register NGO, Dashboard, Donation drives, Drive registrations, Partner blood banks, Notifications, Settings, Organise a camp, Donor certificates |
| 12.7 | Admin (Web) | Admin sign in, Overview, Verifications, Review Metro General Hospital, Users, Blood banks, Abuse reports, System logs |

## 12.3 Donor (Mobile App)

### 12.3.1 Welcome

<img src="screens/donor/01_welcome.png" alt="Donor: Welcome" width="300">

**Users:** Donor

**Purpose:** Introduce the app and send donors to sign in or register.

**Main elements**

- LifeLink logo and tagline
- Get started / Register button
- Log in link for returning donors

**States and validation**

- First-time visitors go to sign-up; returning donors go to log in

**Related endpoints:** `POST /auth/register`, `POST /auth/login`

### 12.3.2 Log in

<img src="screens/donor/02_log-in.png" alt="Donor: Log in" width="300">

**Users:** Donor

**Purpose:** Let a registered donor log in with username and password.

**Main elements**

- Username and password fields
- Log in button
- Forgot password and Create account links

**States and validation**

- A wrong password shows a general error and keeps the username filled in
- On success the home dashboard opens

**Related endpoints:** `POST /auth/login`

### 12.3.3 Create account (Step 1 of 3)

<img src="screens/donor/03_create-account-step-1-of-3.png" alt="Donor: Create account (Step 1 of 3)" width="300">

**Users:** Donor

**Purpose:** Collect the donor's basic details (step 1 of 3).

**Main elements**

- Name, email, phone, age, blood group, and address fields
- Continue button
- Step progress indicator 1 of 3

**States and validation**

- Required fields are validated inline
- Blood group is chosen from a fixed list

**Related endpoints:** `POST /auth/register`

### 12.3.4 Verify identity (Step 2 of 3)

<img src="screens/donor/04_verify-identity-step-2-of-3.png" alt="Donor: Verify identity (Step 2 of 3)" width="300">

**Users:** Donor

**Purpose:** Upload an identity document for admin verification (step 2 of 3).

**Main elements**

- Upload drop-zone for a government ID
- Uploaded-file chip once a file is attached
- Continue button

**States and validation**

- Only allowed file types and sizes are accepted
- The document is private and seen only by Admin

**Related endpoints:** `POST /donors/documents`

### 12.3.5 Verify number (Step 3 of 3)

<img src="screens/donor/05_verify-number-step-3-of-3.png" alt="Donor: Verify number (Step 3 of 3)" width="300">

**Users:** Donor

**Purpose:** Verify the donor's phone number with an OTP (step 3 of 3).

**Main elements**

- Six-digit OTP input
- Resend-code timer
- Verify & continue button

**States and validation**

- A wrong or expired code is rejected
- The donor can go back to change the number

**Related endpoints:** `POST /auth/verify-otp`

### 12.3.6 Create username and password

<img src="screens/donor/06_create-username-password.png" alt="Donor: Create username and password" width="300">

**Users:** Donor

**Purpose:** Set a username and password after the number is verified.

**Main elements**

- Username, password, and confirm-password fields
- Create account button
- Phone-verified confirmation

**States and validation**

- Passwords must match and meet the minimum length
- These credentials are used for future logins

**Related endpoints:** `POST /auth/register`

### 12.3.7 You're eligible

<img src="screens/donor/07_you-re-eligible.png" alt="Donor: You're eligible" width="300">

**Users:** Donor

**Purpose:** Confirm the donor is eligible to donate.

**Main elements**

- Eligibility status card
- Last-donation date and next-eligible date
- Continue to home

**States and validation**

- Shows a deferred state if the donor is not currently eligible

**Related endpoints:** `GET /donor/requests`

### 12.3.8 Home

<img src="screens/donor/08_home.png" alt="Donor: Home" width="300">

**Users:** Donor

**Purpose:** Give the donor a quick overview after login.

**Main elements**

- Donor status (eligible / deferred)
- Nearby requests and upcoming camps
- Bottom tab bar (Home, Requests, History, Profile)

**States and validation**

- Empty state when there are no nearby requests

**Related endpoints:** `GET /donor/requests`, `GET /donor/camps`

### 12.3.9 Requests near you

<img src="screens/donor/09_requests-near-you.png" alt="Donor: Requests near you" width="300">

**Users:** Donor

**Purpose:** List the requests matched to the donor by blood group and location.

**Main elements**

- Filter tabs (All, Urgent, Planned)
- Request cards with group, units, distance, and a Matches tag
- Tap a card for details

**States and validation**

- Empty state when no request matches
- Distance comes from the donor's address

**Related endpoints:** `GET /donor/requests`

### 12.3.10 Donation request

<img src="screens/donor/10_donation-request.png" alt="Donor: Donation request" width="300">

**Users:** Donor

**Purpose:** Show a single request's details so the donor can accept.

**Main elements**

- Blood group, units, hospital, distance, and priority
- Accept and book button
- Eligibility confirmation

**States and validation**

- Accepting adds the donor to the first-come-first-served queue

**Related endpoints:** `GET /donor/requests`, `POST /donor/requests/:id/accept`

### 12.3.11 Book your slot

<img src="screens/donor/11_book-your-slot.png" alt="Donor: Book your slot" width="300">

**Users:** Donor

**Purpose:** Confirm the slot and show where to go after accepting.

**Main elements**

- Location, time, contact, address, and map
- Confirm booking button
- Masked-contact note

**States and validation**

- Contact is via masked numbers; personal numbers stay hidden

**Related endpoints:** `POST /donor/requests/:id/accept`

### 12.3.12 In-app chat

<img src="screens/donor/12_in-app-chat.png" alt="Donor: In-app chat" width="300">

**Users:** Donor

**Purpose:** Let the donor message the hospital or bank without sharing a number.

**Main elements**

- Message thread
- Compose box and send button
- Number-hidden notice

**States and validation**

- Both parties are reachable only through the masked conversation

**Related endpoints:** `GET /conversations`, `POST /conversations/:id/messages`

### 12.3.13 Notifications

<img src="screens/donor/13_notifications.png" alt="Donor: Notifications" width="300">

**Users:** Donor

**Purpose:** Show the donor's alerts.

**Main elements**

- List of notifications (request matched, report ready, camp announced)
- Unread markers

**States and validation**

- Empty state when there are no notifications

**Related endpoints:** `GET /notifications`

### 12.3.14 My donations

<img src="screens/donor/14_my-donations.png" alt="Donor: My donations" width="300">

**Users:** Donor

**Purpose:** Show the donor's past donations and reports.

**Main elements**

- List of past donations with dates and outcomes
- Link to each tested report

**States and validation**

- Empty state for a donor who has not donated yet

**Related endpoints:** `GET /donor/reports`

### 12.3.15 Profile

<img src="screens/donor/15_profile.png" alt="Donor: Profile" width="300">

**Users:** Donor

**Purpose:** Show the donor's profile summary.

**Main elements**

- Name, blood group, and donor status
- Links to personal information and reports
- Log out

**States and validation**

- Deferred/blocked state is shown here when it applies

**Related endpoints:** `GET /donor/reports`

### 12.3.16 Personal information

<img src="screens/donor/16_personal-information.png" alt="Donor: Personal information" width="300">

**Users:** Donor

**Purpose:** Let the donor view and update personal details.

**Main elements**

- Editable name, contact, and address fields
- Save button

**States and validation**

- Changes are validated before saving

**Related endpoints:** `PATCH /donor/profile`

### 12.3.17 Home dashboard

<img src="screens/donor/17_home-dashboard.png" alt="Donor: Home dashboard" width="300">

**Users:** Donor

**Purpose:** The home screen from which the side menu opens.

**Main elements**

- Status and nearby requests
- Hamburger (menu) button
- Bottom tab bar

**States and validation**

- Opening the menu reveals the full navigation

**Related endpoints:** `GET /donor/requests`

### 12.3.18 Side menu

<img src="screens/donor/18_side-menu.png" alt="Donor: Side menu" width="300">

**Users:** Donor

**Purpose:** Give access to the donor's account areas.

**Main elements**

- My details, past donations, last / update report
- Notifications, customer support
- Log out

**States and validation**

- Unread badges appear next to notifications

**Related endpoints:** navigation only

### 12.3.19 Pre-screening after accepting

<img src="screens/donor/19_pre-screening-after-accepting.png" alt="Donor: Pre-screening after accepting" width="300">

**Users:** Donor

**Purpose:** Collect screening answers after a donor accepts a request.

**Main elements**

- Yes/No safety questions
- FIFO-queue note
- Submit for review button

**States and validation**

- The team or AI reviews the answers; low-confidence cases go to a human
- Required answers must be filled

**Related endpoints:** `POST /donor/requests/:id/screening`

### 12.3.20 Donation report

<img src="screens/donor/20_donation-report.png" alt="Donor: Donation report" width="300">

**Users:** Donor

**Purpose:** Deliver the tested report after donating.

**Main elements**

- Report summary (group, volume, screening, next eligible)
- Download report button
- Sent-to-email note

**States and validation**

- Available through the app, email, and dashboard

**Related endpoints:** `GET /donor/reports`

### 12.3.21 Cancel a request

<img src="screens/donor/21_cancel-a-request.png" alt="Donor: Cancel a request" width="300">

**Users:** Donor

**Purpose:** Let the donor cancel an accepted request.

**Main elements**

- Request summary
- Cancellation count warning
- Cancel / keep-commitment buttons

**States and validation**

- A third cancellation leads to a temporary block
- The slot is reopened to others

**Related endpoints:** `POST /donor/requests/:id/cancel`

### 12.3.22 Blocked after 3 cancels

<img src="screens/donor/22_blocked-after-3-cancels.png" alt="Donor: Blocked after 3 cancels" width="300">

**Users:** Donor

**Purpose:** Explain the temporary block after three cancellations.

**Main elements**

- Blocked-status message
- What the donor can still do
- Contact-team-to-unblock button

**States and validation**

- Request-accepting is paused until the team unblocks the account

**Related endpoints:** `POST /donor/requests/:id/cancel`

## 12.4 Hospital (Web)

### 12.4.1 Sign in

![Hospital: Sign in](screens/hospital/01_sign-in.png)

**Users:** Hospital

**Purpose:** Let an approved hospital log in.

**Main elements**

- Email and password fields
- Log in button
- Register link

**States and validation**

- Only approved hospitals can access the dashboard

**Related endpoints:** `POST /auth/login`

### 12.4.2 Register hospital

![Hospital: Register hospital](screens/hospital/02_register-hospital.png)

**Users:** Hospital

**Purpose:** Register a hospital with a licence document.

**Main elements**

- Facility details and licence-document upload
- Submit for approval button

**States and validation**

- The account starts pending until an administrator approves it

**Related endpoints:** `POST /auth/register`, `POST /organisations/documents`

### 12.4.3 Dashboard

![Hospital: Dashboard](screens/hospital/03_dashboard.png)

**Users:** Hospital

**Purpose:** Give the hospital an overview and a quick request form.

**Main elements**

- Stat tiles (active requests, fulfilled, avg time, nearby banks)
- Quick new-request form
- Active-requests table with type and status

**States and validation**

- Empty state when there are no active requests

**Related endpoints:** `GET /hospital/requests`, `POST /hospital/requests`

### 12.4.4 Raise a blood request

![Hospital: Raise a blood request](screens/hospital/04_raise-a-blood-request.png)

**Users:** Hospital

**Purpose:** Raise a blood request and choose its type.

**Main elements**

- Request type toggle (Emergency / Normal)
- Blood group, units, patient/ward, required-by
- Routing hint, Submit and Save-draft

**States and validation**

- Emergency routes to banks only; normal routes to nearby donors first, then banks

**Related endpoints:** `POST /hospital/requests`

### 12.4.5 Blood availability

![Hospital: Blood availability](screens/hospital/05_blood-availability.png)

**Users:** Hospital

**Purpose:** Search nearby tested bank stock for a group.

**Main elements**

- Group and distance filters
- Results table of banks with distance, units, and status
- Notify-donors option when no stock

**States and validation**

- Empty state when no bank has stock nearby

**Related endpoints:** `GET /hospital/find`

### 12.4.6 My requests

![Hospital: My requests](screens/hospital/06_my-requests.png)

**Users:** Hospital

**Purpose:** List the hospital's requests and their status.

**Main elements**

- Filter tabs (All, Active, Fulfilled)
- Table with type, raised time, status, and Track
- Type badges (Emergency / Normal)

**States and validation**

- Each row links to the tracking view

**Related endpoints:** `GET /hospital/requests`

### 12.4.7 Request #1042

![Hospital: Request #1042](screens/hospital/07_request-1042.png)

**Users:** Hospital

**Purpose:** Track a single request and confirm receipt.

**Main elements**

- Status timeline (received, seen, response)
- Source & contact card with masked contact
- Confirm-receipt button

**States and validation**

- Collection and receipt steps are pending until confirmed

**Related endpoints:** `GET /hospital/requests/:id`, `PATCH /hospital/requests/:id/confirm-receipt`

### 12.4.8 Notifications

![Hospital: Notifications](screens/hospital/08_notifications.png)

**Users:** Hospital

**Purpose:** Show the hospital's alerts.

**Main elements**

- List of notifications (request seen, reserved, out for collection)
- Unread markers

**States and validation**

- Empty state when there are no notifications

**Related endpoints:** `GET /notifications`

### 12.4.9 Settings

![Hospital: Settings](screens/hospital/09_settings.png)

**Users:** Hospital

**Purpose:** Manage the hospital account.

**Main elements**

- Facility details
- Password and preferences
- Log out

**States and validation**

- Changes are validated before saving

**Related endpoints:** `PATCH /hospital/profile`

## 12.5 Blood Bank (Web)

### 12.5.1 Sign in

![Blood Bank: Sign in](screens/blood-bank/01_sign-in.png)

**Users:** Blood Bank

**Purpose:** Let an approved blood bank log in.

**Main elements**

- Email and password fields
- Log in button
- Register link

**States and validation**

- Only approved banks can access the dashboard

**Related endpoints:** `POST /auth/login`

### 12.5.2 Register blood bank

![Blood Bank: Register blood bank](screens/blood-bank/02_register-blood-bank.png)

**Users:** Blood Bank

**Purpose:** Register a blood bank with a licence document.

**Main elements**

- Bank details and licence-document upload
- Submit for approval button

**States and validation**

- The account starts pending until an administrator approves it

**Related endpoints:** `POST /auth/register`, `POST /organisations/documents`

### 12.5.3 Dashboard

![Blood Bank: Dashboard](screens/blood-bank/03_dashboard.png)

**Users:** Blood Bank

**Purpose:** Show stock, activity, and data-analysis charts.

**Main elements**

- Stat tiles (total units, low-stock group, reservations, tested today)
- Donations-vs-cleared and stock-by-group charts
- Low-stock alert to NGO & donors

**States and validation**

- Highlights a group below its safe threshold

**Related endpoints:** `GET /bank/inventory`

### 12.5.4 Inventory

![Blood Bank: Inventory](screens/blood-bank/04_inventory.png)

**Users:** Blood Bank

**Purpose:** Manage stock by blood group with threshold alerts.

**Main elements**

- Stock table with units, min threshold, and status
- Update-stock and Notify-NGO &-donors buttons
- Low-stock banner

**States and validation**

- A group below its minimum is flagged Low

**Related endpoints:** `GET /bank/inventory`, `PATCH /bank/inventory/:group`, `POST /bank/alerts`

### 12.5.5 Reservations

![Blood Bank: Reservations](screens/blood-bank/05_reservations.png)

**Users:** Blood Bank

**Purpose:** Show requests routed to the bank and let staff respond.

**Main elements**

- Incoming requests table
- Reserve / decline actions
- Status badges

**States and validation**

- Reserving a unit holds it inside a transaction

**Related endpoints:** `GET /bank/requests`, `PATCH /bank/requests/:id/respond`

### 12.5.6 Test results

![Blood Bank: Test results](screens/blood-bank/06_test-results.png)

**Users:** Blood Bank

**Purpose:** Record a donation's test outcome and send the report.

**Main elements**

- Donor and donation details
- Screening outcome (pass / fail)
- Send-report-to-donor-&-hospital button

**States and validation**

- Released units are added to stock; failed units are discarded

**Related endpoints:** `PATCH /bank/donations/:id/result`

### 12.5.7 Donor deferrals

![Blood Bank: Donor deferrals](screens/blood-bank/07_donor-deferrals.png)

**Users:** Blood Bank

**Purpose:** Manage deferred donors.

**Main elements**

- List of deferred donors with reason and date
- Update-deferral action

**States and validation**

- A deferred donor is not matched to requests until cleared

**Related endpoints:** `PATCH /bank/donors/:id/deferral`

### 12.5.8 Notifications

![Blood Bank: Notifications](screens/blood-bank/08_notifications.png)

**Users:** Blood Bank

**Purpose:** Show the bank's alerts.

**Main elements**

- List of notifications (new request, low stock, donor arriving)
- Unread markers

**States and validation**

- Empty state when there are no notifications

**Related endpoints:** `GET /notifications`

### 12.5.9 Settings

![Blood Bank: Settings](screens/blood-bank/09_settings.png)

**Users:** Blood Bank

**Purpose:** Manage the blood-bank account.

**Main elements**

- Bank details
- Password and preferences
- Log out

**States and validation**

- Changes are validated before saving

**Related endpoints:** `PATCH /bank/profile`

### 12.5.10 Raise our own request

![Blood Bank: Raise our own request](screens/blood-bank/10_raise-our-own-request.png)

**Users:** Blood Bank

**Purpose:** Let the bank raise its own restock request.

**Main elements**

- Blood group, units, and reason
- Route-to toggle (partner banks / donor drive)
- Open-requests table

**States and validation**

- Self-requests are handled within the bank network, not sent to hospitals

**Related endpoints:** `POST /bank/requests/new`

### 12.5.11 Donation collection

![Blood Bank: Donation collection](screens/blood-bank/11_donation-collection.png)

**Users:** Blood Bank

**Purpose:** Record a completed donation and who receives the report.

**Main elements**

- Donor, volume, and screening outcome
- Who-gets-the-report list (donor, hospital, inventory)
- Send-report button

**States and validation**

- Masked contact is available if the donor must be reached

**Related endpoints:** `POST /bank/donations`, `PATCH /bank/donations/:id/result`

## 12.6 NGO (Web)

### 12.6.1 Sign in

![NGO: Sign in](screens/ngo/01_sign-in.png)

**Users:** NGO

**Purpose:** Let an approved NGO log in.

**Main elements**

- Email and password fields
- Log in button
- Register link

**States and validation**

- Only approved NGOs can access the dashboard

**Related endpoints:** `POST /auth/login`

### 12.6.2 Register NGO

![NGO: Register NGO](screens/ngo/02_register-ngo.png)

**Users:** NGO

**Purpose:** Register an NGO with a licence document.

**Main elements**

- Organisation details and licence-document upload
- Submit for approval button

**States and validation**

- The account starts pending until an administrator approves it

**Related endpoints:** `POST /auth/register`, `POST /organisations/documents`

### 12.6.3 Dashboard

![NGO: Dashboard](screens/ngo/03_dashboard.png)

**Users:** NGO

**Purpose:** Give the NGO an overview of drives and alerts.

**Main elements**

- Stat tiles (upcoming drives, registrations, low-stock alerts)
- Recent activity
- Shortcut to organise a camp

**States and validation**

- Shows low-stock alerts forwarded from banks

**Related endpoints:** `GET /ngo/camps`

### 12.6.4 Donation drives

![NGO: Donation drives](screens/ngo/04_donation-drives.png)

**Users:** NGO

**Purpose:** List the NGO's donation drives.

**Main elements**

- Drives table with date, area, and status
- Create-drive button

**States and validation**

- Empty state when no drive is planned

**Related endpoints:** `GET /ngo/camps`

### 12.6.5 Drive registrations

![NGO: Drive registrations](screens/ngo/05_drive-registrations.png)

**Users:** NGO

**Purpose:** Show donors registered for a drive.

**Main elements**

- Registrations table with donor and blood group
- Counts by group

**States and validation**

- Empty state before any donor registers

**Related endpoints:** `GET /ngo/camps/:id/registrations`

### 12.6.6 Partner blood banks

![NGO: Partner blood banks](screens/ngo/06_partner-blood-banks.png)

**Users:** NGO

**Purpose:** Show partner banks the NGO coordinates with.

**Main elements**

- Partner banks list with location
- Low-stock status per bank

**States and validation**

- Used to target drives where stock is short

**Related endpoints:** `GET /ngo/partners`

### 12.6.7 Notifications

![NGO: Notifications](screens/ngo/07_notifications.png)

**Users:** NGO

**Purpose:** Show the NGO's alerts.

**Main elements**

- List of notifications (low-stock alert, registration, camp reminder)
- Unread markers

**States and validation**

- Empty state when there are no notifications

**Related endpoints:** `GET /notifications`

### 12.6.8 Settings

![NGO: Settings](screens/ngo/08_settings.png)

**Users:** NGO

**Purpose:** Manage the NGO account.

**Main elements**

- Organisation details
- Password and preferences
- Log out

**States and validation**

- Changes are validated before saving

**Related endpoints:** `PATCH /ngo/profile`

### 12.6.9 Organise a camp

![NGO: Organise a camp](screens/ngo/09_organise-a-camp.png)

**Users:** NGO

**Purpose:** Plan a camp using area and blood-group demand.

**Main elements**

- Area, date, and venue fields
- Auto-suggested target groups from shortage data
- Blood-group availability chart and reachable-donor tiles

**States and validation**

- Target groups are suggested from local shortage data

**Related endpoints:** `POST /ngo/camps`

### 12.6.10 Donor certificates

![NGO: Donor certificates](screens/ngo/10_donor-certificates.png)

**Users:** NGO

**Purpose:** Generate and send certificates to donors.

**Main elements**

- Donor list for a drive with Generate buttons
- Certificate preview
- Download-PDF and Send-to-donor buttons

**States and validation**

- Already-sent donors are marked Sent

**Related endpoints:** `POST /ngo/certificates`

## 12.7 Admin (Web)

### 12.7.1 Admin sign in

![Admin: Admin sign in](screens/admin/01_admin-sign-in.png)

**Users:** Admin

**Purpose:** Let the administrator sign in directly.

**Main elements**

- Email and password fields
- Log in button

**States and validation**

- Admins do not self-register; credentials are provided to them

**Related endpoints:** `POST /auth/login`

### 12.7.2 Overview

![Admin: Overview](screens/admin/02_overview.png)

**Users:** Admin

**Purpose:** Give the administrator a platform overview.

**Main elements**

- Summary cards (pending approvals, requests, donations, shortages)
- Recent activity
- Links to detailed reports

**States and validation**

- Empty state when nothing is pending

**Related endpoints:** `GET /admin/reports/*`

### 12.7.3 Verifications

![Admin: Verifications](screens/admin/03_verifications.png)

**Users:** Admin

**Purpose:** List organisations awaiting verification.

**Main elements**

- Pending hospitals, blood banks, and NGOs
- Review action per row

**States and validation**

- Empty state when none are pending

**Related endpoints:** `GET /admin/organisations/pending`

### 12.7.4 Review Metro General Hospital

![Admin: Review Metro General Hospital](screens/admin/04_review-metro-general-hospital.png)

**Users:** Admin

**Purpose:** Review one organisation and its documents.

**Main elements**

- Organisation details
- Rendered licence/document viewer
- Approve / reject buttons

**States and validation**

- Rejecting asks for confirmation
- Approval activates the account

**Related endpoints:** `GET /admin/organisations/:id/documents`, `PATCH /admin/organisations/:id/approve`

### 12.7.5 Users

![Admin: Users](screens/admin/05_users.png)

**Users:** Admin

**Purpose:** Manage platform users.

**Main elements**

- Users table with role and status
- Block / unblock actions

**States and validation**

- Blocking asks for confirmation

**Related endpoints:** `GET /admin/users`

### 12.7.6 Blood banks

![Admin: Blood banks](screens/admin/06_blood-banks.png)

**Users:** Admin

**Purpose:** Manage blood banks on the platform.

**Main elements**

- Blood banks table with location and status
- View / manage actions

**States and validation**

- Links to each bank's details

**Related endpoints:** `GET /admin/blood-banks`

### 12.7.7 Abuse reports

![Admin: Abuse reports](screens/admin/07_abuse-reports.png)

**Users:** Admin

**Purpose:** Review abuse reports and moderate.

**Main elements**

- Reports table with reporter, target, and reason
- Take-action buttons

**States and validation**

- Empty state when there are no reports

**Related endpoints:** `GET /admin/abuse-reports`

### 12.7.8 System logs

![Admin: System logs](screens/admin/08_system-logs.png)

**Users:** Admin

**Purpose:** Show the administrator audit trail.

**Main elements**

- Audit-log table of admin actions with timestamps
- Filters by action and date

**States and validation**

- Read-only record of who did what

**Related endpoints:** `GET /admin/audit-logs`
