# StudDeals

Student discounts and digital loyalty stamp cards for campus cafés in Hungary, built around Szeged.

**Live demo:** https://studeals.vercel.app

> This is a public showcase. The StudDeals application code is private, so this repository contains documentation and real screenshots and diagrams only — no application source code, credentials, or user data.

![StudDeals landing page](screenshots/01-landing-real.png)

*Real screenshot of the public landing page, captured 28 December 2026. Demo Café content is sample data.*

![StudDeals for businesses page](screenshots/02-for-businesses-real.png)

*Real screenshot of the public for-businesses page.*

## What it does

StudDeals connects verified students with campus cafés and similar businesses:

- Students verify once, claim student deals as QR vouchers, and collect digital stamps on each visit.
- Cafés publish offers and loyalty cards, scan vouchers or give stamps at the counter, and see views, claims, redemptions, and returning customers for each offer.
- Loyalty cards support tiers, first-visit bonuses, double-stamp hours, and expiry.
- Real cafés near campus can be listed before they join, clearly marked when they are not partners.

## How a stamp is earned

![Diagram of the StudDeals stamp flow](screenshots/03-stamp-flow-diagram.png)

1. **Poster QR is join-only.** Scanning a printed café poster starts registration for that café. A static poster never grants a stamp by itself.
2. **Google-first sign-up with a provisional window.** New students get a 7-day provisional window. Provisional participation is café opt-in and intended for low-value offers; stamps are frozen rather than deleted if verification is not completed in time.
3. **Verify as a student.** Verification can use a university email code, or a student card or enrolment certificate reviewed by an admin. The uploaded photo is deleted once the decision is made, on both approve and reject.
4. **Earn the stamp in person.** Stamps require the café's rotating vendor-screen QR code or a staff scan, so a copied poster cannot be reused to collect stamps from home.
5. **Redeem only when verified.** Reward hand-over requires verified student status, including when staff confirm a redemption.

Vouchers are single-use and time-limited, and staff confirm them by scanning at the till.

## Roles

- **Student** — verifies student status, claims vouchers, collects stamps, redeems rewards.
- **Vendor / café** — manages the café profile, offers, and loyalty card; staff use a PIN-based scan mode at the counter.
- **Admin** — reviews student proof and platform activity. The admin area requires multi-factor authentication.

## Built with

- Next.js (App Router), React, and TypeScript
- Tailwind CSS
- Supabase for authentication, Postgres with row-level security, and storage used during student-proof review
- Vercel for hosting
- English and Hungarian interface copy

![StudDeals architecture diagram](screenshots/04-architecture-diagram.png)

More detail: [docs/architecture.md](docs/architecture.md)

## Security and privacy choices

- Role-separated student, vendor, and admin areas, with MFA required for admin.
- Rotating signed vendor QR tokens and short-lived student/voucher codes, instead of permanent stamp links.
- Staff scan sessions use hashed PINs.
- Student ID photos are deleted on approve and on reject; only the verification outcome and related non-image records needed for duplicate checks are kept.
- Analytics runs only with consent.
- No payments are taken in the product.

## Status and limits

StudDeals is a live, working portfolio product built by Emmanuel Lamptey to understand loyalty programmes from the student, business, and platform sides.

Honest current status:

- It has **no partner cafés yet**. Cafés shown as not partners are real places near campus, listed for context, and demo numbers are sample data.
- It is not a registered company and takes no payments.
- This showcase does not claim user numbers, revenue, café partnerships, OCR, Apple/Google Wallet support, or email-delivery guarantees.
- The application code remains private. This repository is a product and architecture summary, not an open-source release.

## Try it

Open the live demo and use the sample-data demo accounts linked from the landing page:

https://studeals.vercel.app
