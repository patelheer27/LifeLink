# 1. Introduction

## 1.1 Background

Blood cannot be manufactured — it can only come from donors, and it is needed somewhere almost every minute of the day for surgeries, accidents, childbirth, cancer treatment, and chronic conditions like thalassaemia. Yet the system that moves blood from a willing donor to a patient in need is badly fragmented. Hospitals, blood banks, individual donors, and NGOs each work in their own silo, usually connected only by phone calls, word of mouth, and last-minute social-media appeals. During an emergency, locating a matching unit of the right blood group nearby is slow and uncertain; blood banks have little visibility into real demand; donors rarely know when or where they are actually needed; and NGOs organise donation camps without reliable data on which blood groups are scarce in which areas. Existing tools solve only parts of this problem — a standalone donor registry here, isolated blood-bank software there — but none of them connect every party in a single, coordinated place.

## 1.2 Purpose of the Project

LifeLink is a unified blood-supply and donor-matching platform that brings donors, hospitals, blood banks, NGOs, and administrators together in one connected system. A hospital raises a blood request and the platform routes it intelligently rather than blindly broadcasting it: an **emergency** request is sent to tested blood-bank stock only, for the fastest screened supply, while a **normal (planned)** request first reaches nearby eligible donors by location and falls back to blood banks if it cannot be filled. Donors receive only the requests that match their blood group and area, blood banks keep their inventory and testing up to date, and NGOs plan camps using real shortage data. The concept is comparable to the coordinated supply networks used by large blood-service organisations such as the Red Cross or e-RaktKosh, scoped down to a feature set that can be designed, built, tested, and documented within a single semester.

## 1.3 Overview of the System

The system is made up of a **web application** (for hospitals, blood banks, NGOs, and administrators) and a **mobile application** (for donors), with five types of registered users. Visitors who are not logged in (guests) can view general information about the platform and register (section 8.1).

- **Donors** register with phone-number (OTP) verification and an identity document, receive donation requests matched to their blood group and location, accept a request, complete a short pre-screening form, donate, and receive their tested report through the app, email, and dashboard.
- **Hospitals** register their facility (with a licence document for approval), raise emergency or normal blood requests, track each request's status (received, seen, response), and confirm collection of the units they receive.
- **Blood Banks** register and maintain their blood inventory, record donation and test outcomes, send the results to the donor and hospital, raise their own restock requests, and automatically alert NGOs and nearby donors when a blood group runs low.
- **NGOs** register (with a licence document), coordinate with blood banks, organise donation camps based on area and blood-group demand, notify donors in advance, and generate donation certificates for donors.
- **Administrators** verify and approve new hospitals, blood banks, and NGOs by checking their licences and documents, oversee all requests on the platform, moderate activity, and view management reports.

An **AI-assisted feature** reviews a donor's pre-screening answers together with eligibility signals such as the date of their last donation and flags whether the donor is fit to proceed, speeding up approval and keeping the first-come-first-served (FIFO) donation queue moving while reducing manual checking for staff.

## 1.4 Intended Audience

This document is intended for the project guide and evaluators who assess the work, for future developers who may maintain or extend the system, and for any reader who wants to understand how the system was designed and why.

## 1.5 Organisation of This Document

| Section | Title | What it covers |
|---|---|---|
| 1 | Introduction | Background, purpose, and overview |
| 2 | Project Definition | Problem statement, objectives, scope, and deliverables |
| 3 | Project Profile | Key facts about the project at a glance |
| 4 | Tools and Technology | Technology stack with justification, tools, and deployment environment |
| 5 | Feasibility Study | Technical, economic, operational, schedule, and legal feasibility |
| 6 | Modules of the System | The functional modules, their API endpoints, and the machine-learning module |
| 7 | Features of the System | What the system offers each user, including security features |
| 8 | Users of the System | User roles and their permissions |
| 9 | Architecture Diagram | System architecture and the key design decisions |
| 10 | UML Diagrams | Class, use case, sequence, and activity diagrams |
| 11 | Database Design | Entity-relationship diagram and data dictionary |
| 12 | GUI Design | Wireframes of the main user interfaces |
| 13 | MIS Reports Design | Design of the management reports |
| 14 | Conclusion and Future Scope | Summary, testing, limitations, and future scope |
