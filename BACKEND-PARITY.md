# Backend Repository Parity

The API contract describes the linked GitHub backend branch `Production`. The email/password signup and login routes, profile route, and password-auth migration were pushed to that branch in commit `dd0be3e`. The latest local backend changes listed below are not pushed or deployed yet.

## Backend additions on `Production`

| Route or file | Behavior | Status |
| --- | --- | --- |
| `POST /v1/auth/signup` | Email/password account creation | Present on `Production` (commit `dd0be3e`) |
| `migrations/20261208_household_estate_shared_roles.sql` | Adds Household/Estate memberships to one account while preserving Collector/Admin role separation | Added locally; apply in Supabase before deploying auth changes |
| `POST /v1/auth/admin/login` | Dedicated Admin portal login; general user login refuses Admin accounts | Implemented locally; push and deploy pending |
| `POST /v1/auth/login` | Email or phone/password login | Present on `Production` (commit `dd0be3e`) |
| `POST /v1/auth/google` | Fixes Collector Google signup's PostgreSQL `42P08` role-parameter ambiguity; safely handles duplicate-account races and reports setup errors | Implemented locally; push and deploy pending |
| `migrations/20261210_user_email_length.sql` | Aligns `users.email` with the 254-character limit already accepted by frontend/auth routes | Added locally; apply in Supabase before deploying matching auth code |
| `PATCH /v1/users/profile` | Update profile fields without rebuilding recurring pickups; Collector can add or correct a contact phone | Household/Estate behavior is present on `Production`; Collector support implemented locally, push and deploy pending |
| `GET /v1/users/profile` | Return the authenticated user's profile and expiring signed avatar URL | Implemented in local backend checkout; push and deploy pending |
| `PUT /v1/users/profile/avatar` | Validate and store a private profile image in Supabase Storage | Implemented in local backend checkout; migration, environment settings, push, and deploy pending |
| `PATCH /v1/auth/password` | Verify current password and save a new password hash | Implemented in local backend checkout; push and deploy pending |
| `POST /v1/auth/password/reset-request` | Send an expiring reset link for non-admin email/password accounts | Implemented locally; requires migration and Resend environment settings |
| `POST /v1/auth/password/reset` | Consume a one-time reset token for non-admin accounts | Implemented locally; migration, push, and deploy pending |
| `migrations/20261208_password_reset_tokens.sql` | Stores hashed, expiring, one-use password reset tokens | Added locally; apply in Supabase before deployment |
| `GET /v1/collectors/profile` | Return whether contact phone exists, KYC status, and badge ID; SMS OTP is not part of approval | Updated locally; push and deploy pending |
| `migrations/20261125_password_auth.sql` | Adds password hash storage and case-insensitive email index | Present on `Production`; user reports manual application to Supabase |
| `migrations/20261126_profile_avatar.sql` | Adds the private avatar object-path column to `users` | Added locally; apply after the `users` table exists |
| `POST /v1/collectors/kyc/files/{kind}` | Authenticated raw-byte upload for private ID, selfie, or vehicle files; 5 MB max | Implemented locally; migration, push, deploy, and Supabase bucket setup pending |
| `POST /v1/collectors/kyc` | Accepts collector-owned upload paths plus a typed vehicle plate | Updated locally; migration, push, deploy, and Supabase bucket setup pending |
| `GET /v1/admin/collectors/pending` | Keeps pending applications visible when signed private-file links fail and reports evidence availability | Updated locally; push and deploy pending |
| `GET /v1/admin/collectors/pending` | Lists signup review, submitted KYC, and changes-requested states | Updated locally; push and deploy pending |
| `GET /v1/admin/collectors/history` | Lists recorded collector approval/rejection decisions | Added locally; migration, push, and deploy pending |
| `PATCH /v1/admin/collectors/{id}/verify` | Allows approve/reject only while application is `PENDING`; stale decisions return `409` | Updated locally; push and deploy pending |
| `migrations/20261208_collector_verification_history.sql` | Records who approved/rejected, when, and the resulting badge; backfills known previous approvals | Added locally; apply in Supabase before review actions |
| `migrations/20261208_collector_kyc_uploads.sql` | Adds vehicle fields and configures private `collector-kyc` bucket | Added locally; apply after `collector_profiles` exists |
| `migrations/20261208_collector_badge_sequence.sql` | Creates `public.badge_seq` and initializes it after existing `RC-###` badges so Admin approvals can assign badges | Added locally; apply after `collector_profiles` exists |
| `GET /v1/collector/summary` | Returns the approved collector's live completion and weight totals plus recent jobs | Implemented locally; push and deploy pending |
| `GET /v1/collector/history` | Returns the collector's paginated pickup records | Implemented locally; push and deploy pending |
| `GET /v1/pickups/history` | Returns the authenticated Household/Estate account's paginated pickup records | Implemented locally; push and deploy pending |
| `GET /v1/admin/pickups/history` | Returns stable 10-item pages of platform pickup records for Admin review | Implemented locally; push and deploy pending |
| `POST /v1/collector/pickups/{id}/scale-photo` | Uploads scale-photo evidence to a private bucket for an assigned arrived pickup | Implemented locally; migration, push, and deploy pending |
| `migrations/20261208_pickup_evidence.sql` | Adds `scale_photo_path` and configures the private `pickup-evidence` bucket | Added locally; apply after `pickups` exists |
| `GET /v1/admin/users` | Lists non-admin accounts and suspension state for the Admin workspace | Implemented locally; migration, push, and deploy pending |
| `PATCH /v1/admin/users/{id}/suspension` | Suspends/restores non-admin accounts with a required reason and audit entry | Implemented locally; migration, push, and deploy pending |
| `DELETE /v1/admin/pickups/{id}` | Soft-removes only a not-yet-started scheduled pickup and automatically audits the action | Implemented locally; push and deploy pending |
| `POST /v1/admin/pickups/{id}/purge` | Permanently purges a selected pickup, linked disputes/ledger entries, reverses its wallet balance, and records an audit event | Implemented locally; apply purge migration, push, deploy |
| `DELETE /v1/admin/disputes/{id}/purge` | Deletes a selected dispute only and preserves its pickup and wallet | Implemented locally; apply purge migration, push, deploy |
| `DELETE /v1/admin/users/{id}/purge` | Permanently deletes a non-Admin account and its related records; preserves other users' pickups and detaches collector assignment | Implemented locally; apply purge migration, push, deploy |
| `GET /v1/admin/moderation/history` | Lists recent Admin account and pickup moderation actions | Implemented locally; migration, push, and deploy pending |
| `migrations/20261209_admin_moderation.sql` | Adds suspension state, pickup removal metadata, and Admin action history | Added locally; apply in Supabase before deploying |
| `migrations/20261210_admin_test_data_purge.sql` | Adds audited Admin action/entity types for permanent test pickup, dispute, and account cleanup | Added locally; apply after the Admin moderation migration |
| `PATCH /v1/admin/collectors/{id}/registration` | First Admin gate accepts or declines a collector signup/contact review | Implemented locally; migration, push, and deploy pending |
| `PATCH /v1/admin/collectors/{id}/verify` | Second Admin gate approves, declines, or sends KYC back with a correction reason | Implemented locally; migration, push, and deploy pending |
| `migrations/20261209_collector_two_stage_review.sql` | Adds first-stage signup status, KYC change-request status, decision history, and widens KYC text fields | Added locally; apply after collector KYC and verification-history migrations |
| `POST /v1/auth/email/change-request` and `POST /v1/auth/email/change-confirm` | Confirm new Household, Estate, or Collector email; requeue Collector contact review | Implemented locally; apply profile-security and email-length migrations, configure Resend, push, deploy |
| `GET /v1/collectors/profile` | Returns approved KYC profile details, masked NIN, revision, and a short-lived own vehicle-photo link | Updated locally; apply profile-security migration, push, deploy |
| `migrations/20261210_collector_vehicle_colors.sql` | Adds optional vehicle and plate color details to collector KYC | Added locally; apply in Supabase before deploying the matching backend |
| Collector KYC updates from Profile | Approved collectors submit revisions from Profile; the verification screen shows status and directs updates to Profile | Implemented locally; apply color migration, push, deploy |
| `POST /v1/collectors/kyc` | Allows an approved collector to submit an updated KYC revision; pickup access pauses while pending | Updated locally; apply profile-security migration, push, deploy |
| `PATCH /v1/admin/collectors/{id}/verify` and `GET /v1/admin/collectors/history` | Records which KYC revision was approved, declined, or returned for corrections | Updated locally; apply profile-security migration, push, deploy |
| `migrations/20261210_collector_profile_security.sql` | Adds vehicle make/model, KYC revision history, and hashed email-change tokens | Added locally; apply after collector KYC, verification-history, and two-stage-review migrations |

Email/password is a separately requested extension: the Master PRD and MVP brief specify Google sign-in. Google sign-in remains available, and frontend `main` now calls the email/password routes.

## Frontend integration on `main`

The frontend connects the static web screens to the backend through `src/js/api.js`, `src/js/integration.js`, and `src/js/admin-portal.js`. User account pages now expose the role-specific profile and logout flow; pickup history is available for Household, Estate, Collector, and Admin roles. Deploy the matching backend changes before expecting these new endpoints to work on the hosted site. This is web integration; it does not provide the PRD's native Android collector app.

The local backend's Supabase Session pooler passed a read-only `SELECT 1` check. The seven tables and columns used by the routes were present, and four material-rate rows were available. Avatar storage needs the private `profile-avatars` bucket; KYC needs `collector-kyc`; scale evidence needs `pickup-evidence`. All use the backend-only Supabase URL and Secret key (or legacy service-role key) and their matching migrations. Collector approval has no SMS provider dependency. NIN review remains manual; no NIMC integration exists. The collector home activity summary reads pickup completion and weight totals from the existing `pickups` table; the system does not record collector earnings.

## Repository layout

- Backend: [Ogundana-ST/capstone-project-backend](https://github.com/Ogundana-ST/capstone-project-backend), branch `Production`.
- Frontend: [ateelabo/recycleconnect](https://github.com/ateelabo/recycleconnect).
- API contract: this standalone repository; it contains specifications and integration documentation, not application code.

The local backend checkout used for the update is `backend-git/`; the successful push advanced `Production` to commit `dd0be3e`. The local `.env` is ignored by Git and holds the private Session pooler URL. Never commit or publish it.

The current local changes pin hosted frontend requests to the Render API, remove `localhost` from the backend startup log, and reject the development Google-token shortcut in production. These changes still need to be pushed and deployed before the hosted site receives them.

Update this contract alongside future backend changes, and recheck each route's implementation status against the target branch.
