# 5. Feasibility Study

A feasibility study checks whether the project can realistically be completed and whether it is worth building. LifeLink was assessed on five dimensions.

## 5.1 Technical Feasibility

The system uses mainstream, well-documented technologies (React for the web, React Native/Expo for the donor app, Node.js, Express, PostgreSQL), all of which the team already knew or could learn from freely available material. TypeScript is used on the web, the mobile app, and the backend, which reduces the learning load for a small team. Phone verification and number masking are delegated to an established SMS provider (Twilio) rather than built from scratch, location matching uses the Google Maps / Geolocation API, and the machine learning component uses a lightweight model (TF-IDF with logistic regression over the screening answers) that trains in seconds on an ordinary laptop. No specialised hardware is needed.

Conclusion: technically feasible.

## 5.2 Economic Feasibility

| Item | Cost during development |
|---|---|
| Development tools (editor, Git, Node.js, Python, PostgreSQL) | Free and open source |
| Hosting (web frontend, backend, database) | Free or low-cost tiers are sufficient for a demonstration |
| SMS / OTP gateway | No charge in test mode |
| Maps / Geolocation API | Free usage tier is sufficient for a demonstration |
| Dataset for the machine learning model | Public / anonymised screening data, no cost |
| Domain name | Optional; the hosting platforms provide free subdomains |

The development cost is essentially the team's time. For a real deployment, costs would include paid hosting for higher traffic, per-message SMS charges in live mode, and metered Maps API usage. Because blood is donated and not sold, LifeLink is not a commercial product; in production it would most plausibly be operated by a hospital network, a blood-bank association, an NGO, or a government health programme, and funded through such an organisation or a grant rather than user fees.

Conclusion: economically feasible for a capstone project, and sustainable in production if run by a health organisation.

## 5.3 Operational Feasibility

- The donor app follows familiar mobile conventions (register, accept, track), so donors need no training.
- Hospitals, blood banks, and NGOs manage their requests, inventory, and camps through simple forms, tables, and dashboards.
- Administrator work is kept light: verifying organisations and reviewing reports.
- The AI-assisted pre-screening reduces staff effort and does not remove their control — it flags likely eligibility, but staff make the final decision — so it fits naturally into the donation workflow.

Conclusion: operationally feasible; users can adopt the system with minimal effort.

## 5.4 Schedule Feasibility

| Weeks | Phase | Main activities |
|---|---|---|
| 1 to 2 | Requirements and planning | Problem definition, scope, feasibility, team roles |
| 3 to 4 | Design | Architecture, database design, UML diagrams, wireframes |
| 5 to 9 | Core development | Authentication and roles, organisation verification, blood requests and routing, donor matching, inventory and testing, camps and certificates, web and mobile screens |
| 10 to 11 | Machine learning component | Dataset preparation, pre-screening model training and evaluation, integration into the backend |
| 12 | Testing | Unit, integration, and manual testing; fixing defects |
| 13 | Deployment and documentation | Deploy the application, finalise documentation |
| 14 | Buffer and submission | Reserve time for delays, final review, presentation |

Conclusion: the scope fits within the available time, with one buffer week for slippage.

## 5.5 Legal and Ethical Feasibility

- LifeLink handles sensitive personal and health-related data (blood group, contact details, donation history, and screening answers), so data collected is limited to what the system needs and personal phone numbers are hidden behind number masking.
- Identity and licence documents are stored securely and are visible only to the administrator for verification.
- User passwords are stored only as salted hashes, and the application never stores card details because it processes no payments.
- The dataset used to train the model contains only anonymised screening text with no identifying personal data, and donors consent to the screening at sign-up.

Conclusion: no legal or ethical obstacles were identified, provided the privacy safeguards above are in place.

## 5.6 Risks and Mitigation

| Risk | Likelihood | Mitigation |
|---|---|---|
| SMS / OTP integration takes longer than planned | Medium | Use the provider's test mode and Verify API early in development |
| Two hospitals are matched to the last available unit, or a donor is double-booked | Medium | Reserve the unit inside a database transaction and run a first-come-first-served (FIFO) queue |
| Model accuracy is too low to be useful | Low | The model only assists; it flags likely eligibility with a confidence score and staff make the final decision |
| Sensitive health or contact data is exposed | Low | Salted password hashes, role-based access control, number masking, and collecting only the minimum data needed |
| Donors accept but do not show up | Medium | Limit repeated cancellations (temporary block after three) and keep the FIFO queue so others can fill in |
| Team member unavailable | Medium | Keep documentation current and use small, regular commits so work can be picked up by others |
| Free hosting / SMS limits are exceeded | Low | The demonstration load is small; the architecture can move to paid tiers without code changes |

## 5.7 Overall Conclusion

The project is technically, economically, operationally, and legally feasible, and can be completed in the planned schedule.
