# 10. UML Diagrams

This section contains the class, use case, and activity diagrams. The architecture diagram is in section 9 and the entity-relationship diagram is in section 11. All diagrams are the ones prepared for LifeLink and exported from the project presentation.

## 10.1 Class Diagram

![LifeLink class diagram](diagrams/class-diagram.png)

LifeLink's backend is organised as functional modules (section 9.3), so the class diagram shows the **core domain types** that the modules pass around rather than a deep inheritance hierarchy. It contains twelve classes covering the people, the blood flow, and the alerting:

- **User** is the base type (`userId`, `name`, `email`, `phone`, `role`, `isVerified`) with `register()`, `login()`, and `logout()`. **Donor**, **Hospital**, **BloodBank**, and **Admin** are *User* specialisations ("is a").
- **Donor** (`bloodGroup`, `dateOfBirth`, `weight`, `lastDonationDate`, `isDeferred`, `isEligible`) `completePrescreening()`, `viewEligibility()`, `respondToRequest()`, `donateBlood()`, and `contactViaApp()`, and makes `Donation`s.
- **Hospital** (`hospitalId`, `address`, `licenseNo`) raises `BloodRequest`s via `raiseBloodRequest()` / `raiseEmergencyRequest()`, and `checkAvailability()`, `trackRequest()`, `receiveStock()`.
- **BloodBank** (`bankId`, `location`) `manageInventory()`, `recordTestResults()`, `updateDeferral()`, `releaseTestedBlood()`, and `generateLowStockAlert()`; it records `Donation`s, manages `Inventory`, and checks stock against `BloodRequest`.
- **BloodRequest** (`requestId`, `bloodGroup`, `units`, `requestType`, `status`, `createdAt`) is fulfilled by a `Donation`.
- **Donation** (`donationId`, `donationDate`, `donationStatus`) produces a `TestResult`.
- **TestResult** (`testId`, `result`, `testedAt`) with `isSafe()`.
- **Inventory** (`stockId`, `bloodGroup`, `units`, `minThreshold`, `lastUpdated`) `checkThreshold()` and raises a low-stock alert as a `Notification`.
- **Notification** (`notifId`, `message`, `type`, `status`) `send()` and notifies the `NGO`.
- **NGO** (`ngoId`, `name`) `organizeDonationCamp()`, which organizes a `DonationCamp`.
- **DonationCamp** (`campId`, `campDate`, `venue`) `registerSlot()`.

The diagram describes the same data as the entity-relationship diagram in section 11.2, but from the application's point of view rather than the database's:

| Entity-relationship diagram (section 11.2) | Class diagram (this section) |
|---|---|
| Tables, columns, and SQL types | Interfaces with TypeScript types (`string`, `number`, `boolean`, `Date`) |
| Foreign key columns such as `request_id` | Associations with multiplicities |
| Status columns stored as `VARCHAR` with a CHECK constraint | Enumerations (`Role`, `RequestType`, `RequestStatus`, `DonationStatus`, and so on) |
| `donations` / `test_results` as plain tables | Composition: a `Donation` produces and owns its `TestResult` |
| `users.password_hash` column | Not part of `User`; the hash never leaves the authentication code (section 7.7.1) |

Field names are camelCase in the code and snake_case in the database and API (sections 11.3 and 6); the data-access layer maps between the two.

## 10.2 Use Case Diagram

![LifeLink use case diagram](diagrams/use-case.png)

The diagram shows the five actors — Donor, Hospital, Blood Bank, NGO, and Admin — and the major things each can do. Register, Login, and Logout apply to every actor and are drawn against the common **User** actor to keep the diagram readable. A guest (a visitor who is not logged in, section 8.1) can only register or log in.

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC1 | Register / Login / Logout | All (User) | Create an account and sign in or out |
| UC2 | Complete pre-screening | Donor | Fill the screening form after accepting a request |
| UC3 | View eligibility status | Donor | See whether they are currently eligible to donate |
| UC4 | Receive donation request notification | Donor | Get notified of a matched request |
| UC5 | Respond to donation request | Donor | Accept or decline a matched request |
| UC6 | Donate blood | Donor | Complete the donation |
| UC7 | Contact via app | Donor | Reach a hospital/bank through masked contact |
| UC8 | Raise blood request | Hospital | Raise a normal (planned) request |
| UC9 | Raise emergency request | Hospital | *Extends* UC8 for urgent needs (routed to banks only) |
| UC10 | Track request status | Hospital | Follow received / seen / response |
| UC11 | Check blood availability | Hospital | *Extends* to Match Donors and Search Other Blood Bank |
| UC12 | Receive stock | Hospital | Confirm receipt of collected units |
| UC13 | Manage inventory | Blood Bank | *Includes* Generate Low-Stock Alert, which *includes* Notify NGO & Donors |
| UC14 | Record test results | Blood Bank | *Includes* Release Tested Blood |
| UC15 | Update donor deferral status | Blood Bank | Mark a donor deferred where needed |
| UC16 | Organize & manage donation camp | NGO | Plan a camp and notify donors |
| UC17 | Verify institutions | Admin | Approve or reject hospitals, blood banks, and NGOs |
| UC18 | Manage users | Admin | Manage, block, or unblock accounts |
| UC19 | Handle abuse reports & take action | Admin | Review reports and moderate |

## 10.3 Activity Diagrams

The use case diagram shows *what* each actor can do; the activity diagrams show *how* each actor's main workflow runs, including the decision points. Every actor begins with registration and then login before reaching their main flow.

### 10.3.1 Donor

![Activity diagram: Donor](diagrams/activity-donor.png)

Registration and OTP login, then the donor receives a matched request, accepts it, completes the pre-screening (which is reviewed, AI-assisted), joins the FIFO queue, donates, and receives the tested report. The flow also covers cancelling a request and the block that follows three cancellations.

### 10.3.2 Hospital

![Activity diagram: Hospital](diagrams/activity-hospital.png)

After login the hospital raises a request and the key decision is the request type: an **emergency** request is routed to nearby blood banks only, while a **normal** request is routed to nearby donors first and falls back to blood banks if it cannot be filled. The hospital then tracks the status and confirms receipt.

### 10.3.3 Blood Bank

![Activity diagram: Blood Bank](diagrams/activity-blood-bank.png)

After login the blood bank manages its inventory; when a group falls below its threshold it generates a low-stock alert to NGOs and donors. It also responds to requests, records donations and test outcomes, and releases or discards units, sending the report to the donor and hospital.

### 10.3.4 NGO and Admin

![Activity diagram: NGO](diagrams/activity-ngo.png)

The NGO registers (with licence) and, once approved, organises donation camps based on area and blood-group demand, notifies donors, and issues certificates.

![Activity diagram: Admin](diagrams/activity-admin.png)

The admin signs in directly and verifies institutions by checking their licences/documents, manages users, and handles abuse reports.
