# StudDeals architecture

This document summarises the private StudDeals application at a public level. It contains no source code, schema dumps, credentials, environment values, or user data.

![StudDeals architecture diagram](../screenshots/03-architecture-diagram.png)

## Shape of the system

StudDeals is a mobile-first web application for three roles: student, vendor (café), and admin.

- **Next.js on Vercel** serves the public landing page and the role-separated student, vendor, and admin areas. The stack is Next.js App Router, React, TypeScript, and Tailwind CSS, with English and Hungarian copy.
- **Supabase** provides authentication, the Postgres database with row-level security, and file storage used while student proof is under review.
- **Server-side route handlers** enforce the rules that must not be trusted to the browser: stamp earning, voucher confirmation, verification decisions, and verified-before-reward checks.

## QR and stamp flow

The central anti-fraud decision is that a printed poster QR code is **join-only**:

1. The poster carries a café-bound join intent and starts registration for that café.
2. Sign-up is Google-first, with a 7-day provisional window. Provisional offers are café opt-in and low-value; unverified stamps freeze rather than being deleted if the window lapses.
3. A stamp is earned only by scanning the café's rotating, signed vendor-screen QR token, or by a staff scan at the counter.
4. Vouchers are single-use and time-limited. Staff confirm redemption by scanning, and reward hand-over re-checks verified student status server-side.

Staff scan mode uses hashed PINs with an HttpOnly session cookie, so counter staff do not need the café owner's login.

## Verification and data retention

Students verify with a university email code, or by uploading a student card or enrolment certificate for admin review.

- The uploaded student-proof photo is deleted when the admin approves or rejects it. If deletion fails, the record is kept in a retryable state rather than silently cleared.
- Only the verification status, method, date, institution, and a hashed card number for duplicate checks are retained after the decision.
- Analytics is consent-gated.
- No payments are taken.

## Access control

- Middleware refreshes the session, redirects unauthenticated users, and separates student, vendor, and admin areas.
- The admin area requires MFA.
- Database access is constrained by Postgres row-level security, and privileged service-role access stays server-side.

## Known limits

- No partner cafés yet; listed non-partner cafés and demo figures are context and sample data, not traction.
- No OCR verification decision, Apple/Google Wallet pass, or payment flow is claimed.
- Operational details such as backups, monitoring, and deployment protection are intentionally not described here unless they are verified and current.
