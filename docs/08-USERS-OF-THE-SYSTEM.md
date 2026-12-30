# 8. Users of the System

## 8.1 User Roles

| Role | Who they are | What they mainly do |
|---|---|---|
| **Guest** | A visitor who is not logged in | View general information about the platform; register or log in |
| **Donor** | A registered blood donor (mobile app) | Receive matched requests, accept and donate, complete pre-screening, view reports, and join camps |
| **Hospital** | An approved hospital | Raise emergency/normal blood requests, find blood, and track fulfilment |
| **Blood Bank** | An approved blood bank | Manage inventory and testing, respond to requests, raise alerts, and record donations |
| **NGO** | An approved non-profit organisation | Organise donation camps and issue donor certificates |
| **Admin** | A platform administrator | Verify and approve organisations, oversee all activity, moderate, and view reports |

A person registers either as a **donor** (confirming their phone number by OTP and uploading an identity document) or as an **organisation** — hospital, blood bank, or NGO — by uploading a licence/registration document. An organisation account cannot operate until an administrator approves it. Administrator accounts are created by the platform owner and cannot be self-registered.

## 8.2 Permissions Matrix

| Action | Guest | Donor | Hospital | Blood Bank | NGO | Admin |
|---|---|---|---|---|---|---|
| View general information | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Register and log in | ✓ | | | | | |
| See matched requests, accept / cancel | | ✓ | | | | |
| Submit pre-screening and view own reports | | ✓ | | | | |
| Register for donation camps | | ✓ | | | | |
| Raise blood requests and confirm receipt | | | ✓ | | | |
| Find / search blood-bank stock | | | ✓ | | | |
| Manage inventory and record donations/tests | | | | ✓ | | |
| Respond to / reserve stock for requests | | | | ✓ | | |
| Send low-stock alerts and raise own requests | | | | ✓ | | |
| Organise camps and generate certificates | | | | | ✓ | |
| Masked contact with another party | | ✓ | ✓ | ✓ | | |
| Approve or reject organisations | | | | | | ✓ |
| View all requests and activity | | | | | | ✓ |
| Manage, block, or unblock users | | | | | | ✓ |
| Review abuse reports / moderate | | | | | | ✓ |
| View platform-wide MIS reports | | | | | | ✓ |
| View own-organisation reports | | | ✓ | ✓ | ✓ | |

## 8.3 User Characteristics

| Role | Technical skill expected | Typical usage |
|---|---|---|
| Donor | Basic: comfortable using a mobile app | Short, occasional sessions on a phone, usually when a matching request or camp appears |
| Hospital | Basic to moderate: can fill forms and read tables | Regular sessions on desktop to raise and track requests, often time-critical |
| Blood Bank | Moderate: manages inventory and test records | Frequent sessions on desktop to keep stock and test outcomes up to date |
| NGO | Basic to moderate: can fill forms and read dashboards | Periodic sessions on desktop to plan camps and issue certificates |
| Admin | Moderate: understands reports and approval workflows | Occasional sessions on desktop |

## 8.4 How Users Access the System

Donors use the LifeLink **mobile app** (Android/iOS). Hospitals, blood banks, NGOs, and administrators use the **web application** through a browser; no installation is needed. Organisation users and administrators share the same login page and are taken to different screens according to their role (see section 12). Guests can view general information and register before logging in.
