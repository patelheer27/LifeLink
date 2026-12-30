# 2. Project Definition

## 2.1 Problem Statement

Blood is needed constantly, but the parties who supply and consume it — donors, hospitals, blood banks, and NGOs — work in separate silos connected only by phone calls, word of mouth, and last-minute appeals. During an emergency, finding a matching unit of the right blood group nearby is slow and uncertain; blood banks have little visibility into real demand; donors do not know when or where they are needed; and NGOs organise camps without data on which blood groups are short in which areas. Existing tools cover only parts of the problem — a donor registry here, isolated blood-bank software there — and none connect every party in one place.

LifeLink addresses this by providing a single, coordinated platform where hospitals can raise blood requests, donors are matched by blood group and location, blood banks manage their inventory and testing, NGOs plan data-driven camps, and administrators verify and oversee every organisation on the platform.

## 2.2 Objectives

1. Provide secure registration and login for donors, hospitals, blood banks, NGOs, and administrators, with access limited to what each role needs.
2. Let administrators verify and approve new hospitals, blood banks, and NGOs by checking their licences and supporting documents.
3. Allow hospitals to raise blood requests of two types — emergency and normal — and track each request's status.
4. Route requests intelligently: an emergency request goes to tested blood-bank stock only, while a normal request reaches nearby eligible donors first and falls back to blood banks if unfilled.
5. Allow donors to register with OTP and identity verification, receive requests matched to their blood group and location, accept, complete a pre-screening, donate, and receive a tested report.
6. Let blood banks manage their inventory, record donation and test outcomes, send results to the donor and hospital, and raise their own restock requests.
7. Automatically alert NGOs and nearby donors when a blood group falls below its safe threshold.
8. Let NGOs organise donation camps based on area and blood-group demand and issue certificates to donors.
9. Protect patients and organisations by enforcing a first-come-first-served (FIFO) donation queue, limiting repeated cancellations, and keeping personal phone numbers hidden through number masking.
10. Reduce manual effort by using a machine learning model to assist the pre-screening and eligibility check for donors.
11. Give administrators platform-wide oversight of requests and management (MIS) reports.

## 2.3 Scope

**In scope**

- Five user roles: Donor, Hospital, Blood Bank, NGO, and Admin
- A mobile application for donors and a web application for hospitals, blood banks, NGOs, and administrators
- Registration with OTP verification and identity/licence document upload, with admin approval
- Hospital blood requests with emergency/normal routing logic
- Donor matching by blood group and location, request acceptance, pre-screening, and a FIFO donation queue
- Blood-bank inventory management, test-outcome recording, and report delivery to donor and hospital
- Automatic low-stock alerts to NGOs and nearby donors
- NGO donation-camp organisation using area and blood-group demand, and donor certificate generation
- Contact between parties through masked phone numbers
- Cancellation limits and temporary blocking to discourage misuse
- Management (MIS) reports for administrators
- Pre-screening / eligibility assistance for donors using a machine learning model

**Out of scope**

- Buying or selling blood or any monetary transaction (blood is donated, not sold)
- Live courier or logistics integration for transporting blood units (collection is confirmed manually)
- Integration with external government registries such as e-RaktKosh
- Real-time cold-chain or temperature (IoT) monitoring of stored units
- Automated laboratory testing (test outcomes are entered manually by authorised blood-bank staff)
- Multi-language support (the system is in English only)

## 2.4 Assumptions and Constraints

- Donors have a smartphone with an internet connection; hospitals, blood banks, NGOs, and administrators have a modern web browser.
- OTP delivery and phone-number masking run through an SMS gateway in test mode; no real messages or charges are involved.
- The platform targets a single region and supports a single language (English).
- Medical and test data are entered by authorised blood-bank staff; the system does not perform or automate actual medical testing.
- The system is developed by a small team within one semester, which is why the scope above is deliberately limited.

## 2.5 Deliverables

- The working application: the donor mobile app, the web frontend for hospitals, blood banks, NGOs, and administrators, the backend API, and the database
- The trained pre-screening / eligibility model and its training code
- A GitHub repository containing all source code and this documentation
- A deployed demonstration version of the application
