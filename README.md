# Smart-Attend Mobile App — README  
**Author:** Tushar  
**Role:** Junior Project Manager (SDLC & DevOps Fundamentals)  
**Date:** 13 March 2026

---

## Project Overview
**Smart-Attend** is a mobile-first attendance system for university classrooms that automatically marks student attendance using **geo-fencing** when a student enters the classroom area. Mid-development, the Dean required **Biometric (Face ID) verification** to prevent proxy attendance. This repository contains the assignment deliverables demonstrating a pivot from a rigid Waterfall plan to an Agile (Scrum) workflow and the CI/CD approach for safe, repeatable releases.

---

## Motivation & Problem Statement
Many attendance systems rely solely on location or manual input, which allows proxy attendance (students marking for others). Smart-Attend aims to be:
- **Automatic** — minimal manual steps for students and teachers.
- **Accurate** — combine presence (geo-fence) with identity (Face ID).
- **Privacy-aware** — handle biometric data securely and with consent.
- **Easy to maintain** — deploy updates rapidly via CI/CD pipelines.

The key challenge: Incorporate Face ID mid-development without causing major delays or rework. The solution: switch to Scrum and deliver the project in two focused sprints.

---

## Key Features

### Sprint 1 — MVP (2 weeks)
- Student authentication via university ID
- Basic mobile UI (login, classroom list)
- Geo-fencing detection (10m radius) to mark presence
- Automatic attendance marking on entering the geofence
- Teacher dashboard: real-time view of present students
- Notification to student when attendance is marked
- Admin override for corrections

### Sprint 2 — Face ID Integration (2 weeks)
- Face capture flow & local pre-checks (camera permissions)
- Server-side biometric verification or third-party SDK integration
- Anti-proxy enforcement: attendance confirmed only after Face ID
- Dashboard refinements and audit logs
- Privacy consent screens & data retention controls
- Additional QA, performance tuning and device compatibility fixes

---

## Functional Requirements (high level)
1. Student can log in with university credentials.
2. System detects student inside classroom geofence (≤10m).
3. System marks attendance automatically when geofence + Face ID conditions are satisfied.
4. Teacher can view real-time attendance for their class.
5. Admin can manually override attendance records with an audit trail.
6. Notifications are sent to students when attendance is recorded.

---

## Non-Functional Requirements
- **Security:** Biometric and identity data must be transmitted and stored encrypted (TLS, AES-256 or equivalent).
- **Privacy & Compliance:** Explicit consent UI for biometric use; data retention configuration; minimal storage of biometric templates (or tokenized verification).
- **Performance:** Face verification latency under 2–3s under normal network conditions.
- **Scalability:** Backend should support concurrent verification requests for many classrooms.
- **Compatibility:** Support for common Android and iOS versions used by students.

---

## High-Level Architecture
1. **Mobile App (Client)**  
   - UI: Login, classroom list, attendance notifications, Face ID capture flow.  
   - Geo-fencing service: local geolocation listener and entry detection.  
   - Local pre-checks and client-side validation before calling verification APIs.

2. **Backend API**  
   - Authentication service (university SSO or token-based auth).  
   - Attendance service: receives events (geo-enter, face-verified) and stores attendance records.  
   - Biometric verification service: either integrate a cloud/third-party SDK or run a hosted verification API.  
   - Admin/Teacher portal APIs for dashboard and overrides.

3. **Database & Storage**  
   - User and attendance records (RDBMS).  
   - Biometric artifacts: ideally, do not store raw images. Use one-way templates or a third-party tokenized service.

4. **CI/CD Pipeline**  
   - Build, unit tests, integration tests, security checks, deploy to staging, automated smoke tests, deploy to production/beta distribution.

---

## Data Flow (User Story: student marking attendance)
1. Student opens app and logs in with university ID.
2. Geo-fencing detects entry into classroom radius.
3. App prompts Face ID verification (if Sprint 2 implemented).
4. App sends a verification request (image/template or SDK token) to Biometric service.
5. On successful verification, backend creates an attendance record and notifies the student and teacher dashboard.
6. All events logged with timestamps and device metadata. Admin can view and override with reason.

---

## Sprint Plan (2 × 2-week sprints)

### Sprint 1 (MVP) — commitments
| Task ID | User Story | Priority | Est. Hours |
|--------:|-----------|---------:|-----------:|
| US01 | As a student, I want to login with my university ID so I can access the app | High | 4 |
| US02 | As system, detect student within 10m of classroom to trigger attendance flow | High | 8 |
| US03 | As a teacher, I want a real-time list of present students so I can monitor class | High | 6 |
| US04 | As a student, I want a notification when my attendance is marked so I get confirmation | Medium | 3 |
| US05 | As an admin, I want to manually override attendance so records remain correct | Low | 4 |

### Sprint 2 (Face ID + polish)
| Task ID | User Story | Priority | Est. Hours |
|--------:|-----------|---------:|-----------:|
| US06 | As a student, I want to verify my identity with Face ID so the system prevents proxies | High | 12 |
| US07 | As system, record verification audit logs for compliance | High | 4 |
| US08 | As a teacher, I want enhanced reporting and export of attendance | Medium | 6 |
| US09 | As a user, I want privacy controls and explicit consent screens | High | 3 |

---

## Sprint 1 Backlog (file: `sprint1-backlog.xlsx`)
The backlog spreadsheet included in this repo is the Sprint 1 task list with priorities and estimated hours. Use it for planning and as input to the sprint board (e.g., GitHub Projects, Jira, Trello).

---

## CI/CD Strategy (recommended)
- **Repository:** GitHub (this repo).
- **CI:** GitHub Actions to run on every push/PR:
  - Install dependencies, run lint, run unit tests, run static security scans (e.g., `bandit`, `spotbugs` depending on stack).
  - Run integration tests against a staging environment (Docker-compose or ephemeral test environment).
- **CD:** After successful merge to `main`:
  - Build mobile artifacts (Android APK/AAB, iOS build). For mobile, use fastlane or GitHub Actions mobile workflows.
  - Publish staged builds to TestFlight / Google Play internal testing or distribute via Firebase App Distribution.
  - Run smoke tests and only then promote to production/beta channel.
- **Secrets management:** Use GitHub Secrets for API keys and tokens. Never commit secrets to the repo.

**Example pipeline steps (summary):**
1. `on: [push, pull_request]`
2. `jobs: build-test` — install, lint, run tests.
3. `jobs: build-artifact` — create mobile builds on tagged releases or merge to `main`.
4. `jobs: deploy-staging` — upload to distribution service.
5. `jobs: deploy-prod` — manual approval after staging verification.

---

## Testing Strategy
- **Unit tests:** business logic and utilities.
- **Integration tests:** backend endpoints and database interactions (use test DB).
- **E2E tests:** simulate geo-fence entry and Face ID flow (mock biometric service for deterministic tests).
- **Device compatibility tests:** low-end to mid-range Android and iOS versions (camera differences matter).
- **Security tests:** API penetration checks, secure storage checks for biometric tokens.

---

## Security & Privacy Considerations (critical for biometrics)
- Obtain **explicit consent** from users before using Face ID for attendance. Provide opt-in UI and privacy policy.
- **Minimize data storage:** avoid storing raw images. Use templates or third-party tokenized verification.
- **Encrypt data in transit and at rest:** TLS for network, AES-256 for storage, rotate keys regularly.
- **Access controls:** RBAC for teacher/admin portals and logging for overrides.
- **Retention policy:** define and enforce how long biometric-related data is retained.
- **Compliance:** check local laws and university policies regarding biometric data (e.g., consent and storage rules).
- **Fallback:** support manual override and alternate verification if biometric fails.

---

## Deployment & Release Management
- Use staged rollout for Sprint 2 (Face ID) to a small user group first (canary/beta test).
- Monitor errors and false-positive/negative rates with logs and analytics.
- Maintain rollback procedures (retained previous builds and database migration reversibility).

---

## Repository Contents
- `README.md` — this file
- `Waterfall-Analysis.pdf` — Waterfall failure write-up (deliverable 1)
- `sprint1-backlog.xlsx` — Sprint 1 backlog (deliverable 3)
- (Optional) `waterfall-analysis.md` — source markdown for PDF generation
- (Optional) CI workflow files in `.github/workflows/` (if you add them)

---

## How to review this assignment locally
1. Open this repo in your editor (VS Code).  
2. Verify `Waterfall-Analysis.pdf` and `sprint1-backlog.xlsx` exist.  
3. Open `sprint1-backlog.xlsx` to confirm tasks and hours.  
4. If implementing pipeline, add `.github/workflows/ci.yml` with the steps described above.

---

## Submission Instructions
1. Ensure `Waterfall-Analysis.pdf` and `sprint1-backlog.xlsx` are in the repo root.  
2. Push changes to GitHub: `git add . && git commit -m "Add assignment deliverables" && git push`.  
3. Provide the repository URL to your instructor.

---

## Contact / Notes
- This README focuses on architecture, sprint planning, CI/CD, and privacy — exactly what the assignment expects.  
- For the PDF and backlog files, check they match naming: `Waterfall-Analysis.pdf`, `sprint1-backlog.xlsx`.

---