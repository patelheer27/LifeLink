# 4. Tools and Technology

## 4.1 Technology Stack and Justification

| Choice | Justification |
|---|---|
| React (web frontend) | Component reuse across the hospital, blood bank, NGO, and admin views, which share a lot of UI (dashboards, tables, forms, request cards); the team's prior familiarity reduced ramp-up time. |
| React Native + Expo (donor mobile app) | Donors interact on their phones, so the donor experience is a mobile app; Expo speeds up building and testing, and sharing TypeScript with the web code avoids a second language for a small team. |
| Node.js + Express (backend) | One language (TypeScript) across the web app, the mobile app, and the backend simplified context-switching for a small team; Express's minimalism suited a REST API of this size without the overhead of a heavier framework. |
| TypeScript (frontend, mobile, and backend) | Static types catch mistakes such as a misspelled field or a missing argument at compile time instead of in production, and request/response shapes can be written once and checked on both sides of the API. Plain JavaScript was considered for its zero build step, but blood group, request type (emergency/normal), and request/donation status values are exactly where silent type errors are costly. The trade-off is a compile step (tsc) and some extra type annotations. |
| PostgreSQL | The domain is inherently relational — donors, hospitals, blood banks, requests, matches, donations, and inventory have well-defined foreign-key relationships and need transactional guarantees (e.g. reserving a unit when a request is matched and releasing it if the donation does not complete). A document store was considered but rejected to avoid split-brain across two databases for a project this size; variable fields are instead handled with a flexible JSONB column (see section 11, 11-DATABASE-DESIGN.md). |
| JWT-based auth | Stateless auth avoids server-side session storage, which simplified horizontal scaling considerations even though the deployed version runs a single instance; an access + refresh token pair balances security (short-lived access token) with UX (no forced re-login), and the token carries the user's role (donor, hospital, blood bank, NGO, or admin). |
| Twilio (test mode) | Used for OTP phone verification at donor sign-up and for masked calls/SMS between parties (so personal numbers stay hidden). Chosen for solid India support and an easy test-mode setup; verification is confirmed server-side rather than trusting the client. |
| Google Maps / Geolocation API | Powers donor–request matching by location and the "nearby blood banks" search, which are central to routing normal requests to the closest eligible donors and emergency requests to nearby tested stock. |
| scikit-learn (offline training only) | The pre-screening / eligibility model is a lightweight classifier (TF-IDF on the screening answers combined with simple eligibility signals such as the days since the last donation), which scikit-learn trains in seconds. Training stays offline in Python; the trained weights are exported to JSON and run inside the Node backend, so there is no Python in production. Full reasoning in section 6.10 (06-MODULES-OF-THE-SYSTEM.md). |

## 4.2 Development Tools

| Purpose | Tool |
|---|---|
| Code editor | Visual Studio Code |
| Version control and collaboration | Git and GitHub |
| API testing | Postman |
| Automated testing | Jest (with ts-jest) and Supertest |
| Continuous integration | GitHub Actions |
| Diagrams | PlantUML, with every diagram exported as a PNG image and stored in docs/diagrams/ |
| Wireframes | Hand-built mock screens exported as PNG images |
| Mobile app testing | Expo Go on a physical device and an Android/iOS emulator |
| Machine learning experiments | Python, scikit-learn, Jupyter notebooks |

## 4.3 Hardware and Software Requirements

**Development machine**

- Any modern laptop or desktop with at least 8 GB of RAM
- Node.js (LTS version), Python 3.11, PostgreSQL, and Git installed
- Expo CLI and an Android/iOS emulator (or the Expo Go app on a phone) for the donor app

**End users**

- Donors: an Android or iOS smartphone with the LifeLink app installed and an internet connection
- Hospitals, blood banks, NGOs, and administrators: a device with a modern web browser (Chrome, Firefox, Edge, or Safari) and an internet connection; no installation is required, as these roles use the browser

## 4.4 Deployment Environment

| Component | Platform | Notes |
|---|---|---|
| Web frontend | Vercel | Auto-deploys from main branch |
| Backend API | Render | Web service, auto-deploys from main branch |
| Database | Render (managed PostgreSQL) | Daily automated backups |
| Donor mobile app | Expo | Distributed as an APK / via Expo Go for the demo |

Live demo: https://lifelink-demo.vercel.app (placeholder — replace with actual deployed link)
API base: https://lifelink-api.onrender.com/api/v1 (placeholder)

**Environment variables**

Backend requires (see .env.example):

```env
DATABASE_URL=
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_VERIFY_SERVICE_SID=
GOOGLE_MAPS_API_KEY=
CLIENT_ORIGIN=
```

Web frontend requires:

```env
VITE_API_BASE_URL=
VITE_GOOGLE_MAPS_API_KEY=
```

Donor mobile app requires:

```env
EXPO_PUBLIC_API_BASE_URL=
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=
```

**Deployment steps (first-time setup)**

1. Provision a PostgreSQL instance on Render; copy the connection string to DATABASE_URL.
2. Deploy the backend as a Render web service, pointing to backend/ with build command `npm install && npm run build` (compiles TypeScript to dist/) and start command `npm start`.
3. Run migrations against the deployed database: `npm run migrate` (via Render's one-off job, or locally against the remote DATABASE_URL).
4. Deploy the web frontend (frontend/web/) to Vercel, pointing VITE_API_BASE_URL to the deployed backend URL.
5. Configure the Twilio Verify service (test mode) and set the SID/credentials in the backend environment variables; confirm OTP delivery and number masking work end to end.
6. Build the donor mobile app with Expo (`expo build` / EAS), pointing EXPO_PUBLIC_API_BASE_URL to the deployed backend URL, and share the APK / Expo Go link for the demo.

**Model file**

The pre-screening / eligibility model is a small JSON file (about 1 MB) committed at backend/src/ml/screening_model.json. The backend loads it at startup, so no extra step is needed when deploying. To update the model, retrain in ml/ and run the export script, which refreshes this file (see section 6.10.4 in 06-MODULES-OF-THE-SYSTEM.md).

For local setup instructions, see the root README.md.
