# MVP Traceability

This document tracks the web MVP against the November 2026 MVP Brief and Master PRD. It was reconciled on 10 December 2026 against backend `Production` at remote-tracking commit `e39b681` and frontend `main` at `da35f8d`. The current local working trees also contain the forest-green source and collector map-privacy changes described below; those edits have not been pushed.

**Implemented** means the feature is represented in the inspected app code. It does not prove that the matching Supabase migrations or Render variables are present in production. **Partial** identifies a limitation against the MVP or an external service still needed.

| Requirement | Implementation status |
| --- | --- |
| FR-01 Household/Estate sign-in and onboarding | Google and email/password sign-in, shared Household/Estate account support, onboarding, and role-specific recurring pickup defaults are wired through the frontend and backend. **Partial:** phone number ownership is not OTP-verified. |
| FR-01 Collector KYC and approval | Collector signup/contact review and a separate KYC review are presented as two Admin stages. Private ID, selfie, and vehicle uploads, correction requests, resubmissions, review history, and pickup-access gates are implemented. **Partial:** phone and NIN are manually reviewed; no SMS provider or NIMC lookup is integrated. |
| FR-02 Live rates and household dashboard | Household/Estate dashboard reads rates, pickup, and wallet information from PostgreSQL-backed API routes. Admin can update rates. **Partial:** there is no independent points ledger or points redemption route; displayed wallet value represents Naira. |
| FR-03 Recurring and one-off pickups | Onboarding creates recurring pickups; users can pause/resume, skip a scheduled pickup, and request a one-off pickup. **Partial:** one-off load photos are sent as compressed data URLs stored in the pickup record, rather than uploaded to a private Storage bucket. |
| FR-04 Verified dispatch and map pins | Approved collectors can view eligible pickups and update route status. **Local privacy update:** the working tree now returns only pickup ID, coordinates, address, schedule, and status, and the frontend no longer shows materials or the household load photo. The remote `e39b681` commit still contains those extra response fields until the backend change is pushed and deployed. |
| FR-05 Conditional weighing evidence | Approved collectors can record weights; when the resident is absent, a private scale-photo upload is required. **Partial:** the server checks image type, size, and ownership but cannot prove the photo was taken live. |
| FR-06 Wallet credit and confirmation | Weighing credits the household wallet and records a ledger row; Household/Estate users can confirm or dispute a completed pickup. **Partial:** there is no payment-provider cash-out or separate points ledger, and payout rounding remains an implementation rule. |
| FR-07 Admin portal | Admin can review signup and KYC, manage rates, inspect pickup totals/history, resolve disputes, and moderate or purge non-Admin records with audit history. NIN matching is manual, not automated. |
| Profile and account access | Profile read/update, private avatar upload, logout, password change, and email confirmation routes are wired. **Setup-dependent:** avatar storage and email actions require their migrations and service configuration. |
| Password reset | Household, Estate, and Collector have one-time email reset routes. **Setup-dependent:** apply the password-reset migration and configure the verified Resend sender and backend environment values. Admin password reset is not provided. |
| Native Collector Android app | Not part of the frontend or backend repositories covered by this contract; the reviewed Collector experience here is web-based. |

## External setup and limitations

- The backend connects to PostgreSQL using `DATABASE_URL`; it issues its own JWTs and does not use Supabase Auth.
- Private Storage uploads require the intended Supabase project URL, a server-only secret/service-role key, and the relevant private bucket migrations.
- Migration files in the backend repository do not prove that they have been applied to the deployed Supabase project.
- The backend repository's `db:setup` npm command references `scripts/setup-db.js`, which is absent from the tracked branch. The schema is not initialized by that command.
- The PRD's map privacy rule is reflected in the local unpushed map-pins change; it does not affect the deployed API until that backend change is pushed and deployed.
