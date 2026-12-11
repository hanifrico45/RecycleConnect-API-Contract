# API Guide

## Base path and format

The backend mounts application routes beneath `/v1`. Send and receive JSON with `Content-Type: application/json`. The local server defaults to `http://localhost:3000`; configure a frontend base URL per environment. The PRD's production URL (`https://api.recycleconnect.ng/v1`) is a target, not a verified live service.

The root health endpoints are outside the versioned API: `GET /` returns `{ "app": "RecycleConnect API", "status": "running", "docs": "See README.md" }`; `GET /health` returns `{ "ok": true }`.

The hosted frontend uses `https://recycleconnect-api-2gmy.onrender.com` and ignores browser overrides. `http://localhost:3000` is only the backend's local development address. `ALLOW_DEV_LOGIN=true` enables the `dev:` Google-token shortcut only in non-production environments; the backend rejects that shortcut when `NODE_ENV=production`.

## Supabase configuration status

Supabase hosts PostgreSQL and private profile-avatar, collector-KYC, and pickup-evidence objects for this project. The backend uses the `pg` driver and reads `DATABASE_URL`; keep the connection string in the backend environment, never in frontend code or a committed `.env` file. The backend ignores `.env`. Storage uses private buckets and the backend-only `SUPABASE_URL` plus one service-key variable: `SUPABASE_SECRET_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, or `SUPABASE_SERVICE_KEY`. Never put a service key in frontend code or Git. Apply `migrations/20261126_profile_avatar.sql`, `migrations/20261208_collector_kyc_uploads.sql`, `migrations/20261208_collector_verification_history.sql`, and `migrations/20261208_pickup_evidence.sql` after their respective tables exist. Avatar files allow JPEG, PNG, and WebP up to 2 MB; collector KYC accepts JPEG, PNG, WebP, or PDF ID documents and JPEG, PNG, or WebP selfie/vehicle photos, up to 5 MB each. Scale photos accept JPEG, PNG, and WebP up to 5 MB. These objects are private; admins receive short-lived signed URLs when reviewing evidence.

The current auth routes do not use Supabase Auth: Google sign-in and email/password routes issue the backend's own JWT. Supabase Storage is used for private profile avatars, collector KYC evidence, and collector scale-photo evidence. If the team chooses Supabase Auth, the frontend sign-in flow and backend token verification must be updated together. An API URL or publishable key alone does not connect the existing `pg` database client.

## Authentication and permissions

`POST /v1/auth/google` is public. The client sends a Google `id_token`; on a new account it also sends a role. The backend verifies the token against `GOOGLE_CLIENT_ID`, creates or finds a user, then returns a JWT valid for seven days. The token's audience must exactly match the client ID used by the frontend and configured in the deployed backend. A mismatch returns `401 { "error": "Invalid Google token" }`; missing backend Google/JWT configuration returns `503`. Database failures are logged with sanitized operation and SQLSTATE details, never the ID token, email, or Google subject. Signup SQL explicitly types the role parameter to avoid PostgreSQL `42P08`; concurrent duplicate accounts are re-read or return `409`. Send the returned JWT on protected routes as `Authorization: Bearer <JWT>`. Set the same web client ID in the frontend and backend environment. Google Cloud must list the deployed frontend origin under Authorized JavaScript origins. This ID-token flow does not use a Google client secret.

New Google Collector accounts start in the first Admin review queue. They have no phone number until the Collector adds one in Profile; Admin cannot accept the contact review before that. Collector signup and KYC approval remain required before pickup access.

Admin sign-in is separate from the household, estate, and collector flow. Use `POST /v1/auth/admin/login` from the `/admin/` portal. General email/password and Google sign-in reject existing admin accounts; public signup cannot create an admin account. Admin API routes also require an `ADMIN` JWT.

Roles are `HOUSEHOLD`, `ESTATE`, `COLLECTOR`, and `ADMIN`. Apply `migrations/20261208_household_estate_shared_roles.sql` before deploying the shared-role authentication update. An account can hold both `HOUSEHOLD` and `ESTATE`; Google sign-in or password sign-in activates the role selected on the Continue as screen. The account uses one shared profile, address, schedule, and wallet across those two roles. **Estate Manager** uses the existing household onboarding and dashboard pages; when setting up the Estate role, the first recurring pickup is Saturday at 9:00 AM and later pickups are weekly. Collector and Admin roles cannot be combined with Household/Estate. Collector pickup routes require both an accepted signup review and approved KYC. Admin routes require `ADMIN`. The Google signup route permits new `HOUSEHOLD`, `ESTATE`, and `COLLECTOR` accounts; it does not create a new admin account.

Collector onboarding has two Admin reviews. A new signup and contact number go to Admin first; acceptance unlocks KYC. The collector then submits ID, NIN, selfie, vehicle, and guarantor details for a separate KYC review. Admin can approve, decline with a reason, or send KYC back for corrections. Pickup actions stay locked until both reviews pass. There is no SMS ownership check or NIMC/NINAuth lookup in this repository, so the phone and NIN are reviewed manually and must not be described as automatically verified.

The email/password signup route stores phone numbers without spaces, parentheses, periods, or dashes. It accepts 7–15 digits with an optional leading `+`, fitting the current `users.phone` column limit.

Password reset is an email-link flow for Household, Estate, and Collector only. Apply `migrations/20261208_password_reset_tokens.sql`; configure backend-only `RESEND_API_KEY`, `PASSWORD_RESET_FROM` (verified sender), and `PASSWORD_RESET_URL`. The password reset page URL is `https://recycleconnect-five.vercel.app/pages/reset-password.html`. Tokens are single-use, expire after 30 minutes, and are stored as SHA-256 hashes. There is no reset route for Admin. Requests require the email settings and migration; until then the API returns a configuration error. Resend's email endpoint uses a Bearer API key and accepts a recipient, sender, subject, and HTML body ([Resend email API](https://resend.com/features/email-api)).

Household, Estate, and Collector email changes use a separate confirmation flow. `POST /v1/auth/email/change-request` requires an authenticated self-service account and sends a one-time link to the new address. `POST /v1/auth/email/change-confirm` consumes that link and changes the address only after confirmation. A Collector is returned to the Admin signup/contact review gate; pickup actions remain locked until that review is approved again. Household and Estate accounts retain access after confirmation. Admin accounts cannot use this flow. Apply `migrations/20261210_collector_profile_security.sql` and `migrations/20261210_user_email_length.sql`, and use the existing Resend environment settings above. The confirmation page is `/pages/confirm-email-change.html`. The current email remains unchanged until the new address is confirmed.

Collector KYC may be updated after approval from the Collector's Profile page. The collector submits fresh identity, vehicle, and guarantor details plus private evidence; submission advances the KYC revision and moves the status to `PENDING`, which locks pickup actions until Admin review. Admin sees the vehicle make/model, vehicle and plate colors, and revision, can approve, decline, or request corrections, and each decision records the KYC revision in the review history. The verification page shows a completion message after approval and does not offer KYC editing. The collector profile shows vehicle details, ID type, only the NIN's last four digits, and a short-lived private vehicle-photo link. Apply `migrations/20261210_collector_profile_security.sql` and `migrations/20261210_collector_vehicle_colors.sql` after the collector KYC and verification-history migrations.

Collector approval assigns an `RC-###` badge through `public.badge_seq`. Apply `migrations/20261208_collector_badge_sequence.sql` after `collector_profiles` exists; the migration starts the sequence after the highest existing matching badge. If the KYC columns or sequence are missing, the Admin review/approval routes return a setup-specific `503` response instead of a generic server error.

`GET /v1/pickups/history` returns Household/Estate activity pages, and `GET /v1/collector/history` returns the signed-in collector's pickup pages. Admins can review platform-wide pickup history at `GET /v1/admin/pickups/history`, which returns up to 10 rows. All return `page`, `page_size`, and `total`.

## Error responses

Errors are JSON objects with a single `error` string. The app maps malformed JSON to `400`, invalid upload types to `415`, profile avatars over 2 MB or KYC files over 5 MB to `413`, missing/invalid/expired JWTs to `401`, role or KYC failures to `403`, missing records or routes to `404`, invalid state transitions to `409`, unavailable storage to `503`, and unhandled server errors to `500` with `Something went wrong on the server`. Do not rely on database-specific error text.

Examples:

```json
{ "error": "Missing token. Send Authorization: Bearer <JWT>" }
```

```json
{ "error": "Invalid Google token" }
```

```json
{ "error": "Access denied. Allowed roles: HOUSEHOLD, ESTATE" }
```

## Implemented route inventory

All versioned paths below are under `/v1`. The remote `Production` baseline checked here is commit `e39b681`. A local, unpushed map-pin privacy change is called out explicitly below and in [`BACKEND-PARITY.md`](BACKEND-PARITY.md).

| Method and path | Permission | Purpose |
| --- | --- | --- |
| `POST /auth/google` | Public | Google sign-in and account creation |
| `POST /auth/admin/login` | Public | Dedicated admin email/phone and password sign-in |
| `POST /auth/password/reset-request` | Public; Household, Estate, Collector email only | Send a single-use password reset link; Admin accounts are excluded |
| `POST /auth/password/reset` | Public; one-time token | Save a new password for an eligible non-admin account |
| `POST /auth/email/change-request` | Authenticated Household, Estate, or Collector | Send a single-use email confirmation to a requested new address |
| `POST /auth/email/change-confirm` | Public; one-time token | Confirm and apply an email change; requeues contact review for Collectors |
| `PATCH /auth/password` | Any authenticated role | Change the current account password after verifying the current password |
| `GET /users/profile` | Any authenticated role | Read the caller's profile and a one-hour signed avatar URL |
| `PUT /users/profile/avatar` | Any authenticated role | Store the caller's JPEG, PNG, or WebP avatar in the private Supabase Storage bucket (2 MB max) |
| `PATCH /users/onboarding` | Household, Estate | Save profile and create the first recurring pickup |
| `PATCH /users/pause-toggle` | Household, Estate | Pause/resume recurring pickups |
| `GET /rates` | Any authenticated role | Read material rates |
| `GET /pickups/dashboard` | Household, Estate | Read dashboard, wallet, rates, history, notifications |
| `GET /pickups/history` | Household, Estate | Read all account pickup history in 50-item pages |
| `POST /pickups/one-off` | Household, Estate | Schedule a one-off pickup |
| `PATCH /pickups/{id}/skip` | Household, Estate | Skip a scheduled pickup slot |
| `POST /pickups/{id}/confirm` | Household, Estate | Confirm a completed pickup or open a dispute |
| `PATCH /users/profile` | Household, Estate, Collector | Update profile; Collector can add or correct a contact phone |
| `POST /collectors/kyc` | Collector whose signup review passed | Submit KYC details for separate manual Admin review |
| `POST /collectors/kyc/files/{kind}` | Collector whose signup review passed | Upload private ID, selfie, or vehicle evidence; raw image/PDF bytes, 5 MB max |
| `GET /collectors/profile` | Collector | Read signup/KYC review state, contact and badge status, own vehicle/plate details and colors, revision, masked NIN, and signed vehicle image |
| `GET /collector/summary` | Approved Collector | Read completed pickup count, total weight, open jobs, and recent completed jobs from PostgreSQL |
| `GET /collector/history` | Collector | Read that account's pickup history in 50-item pages |
| `GET /collector/map-pins` | Approved Collector | List eligible pickup pins, optionally by date. The local pending change removes household materials and load-photo fields from this response. |
| `PATCH /collector/pickups/{id}/status` | Approved Collector | Move a pickup to en route or arrived |
| `POST /collector/pickups/{id}/scale-photo` | Approved Collector assigned to an arrived pickup | Upload private scale photo evidence; 5 MB max |
| `POST /collector/pickups/{id}/weigh` | Approved Collector | Record weights and credit household wallet |
| `PATCH /admin/rates` | Admin | Update material rates |
| `GET /admin/collectors/pending` | Admin | List signup reviews, submitted KYC, and KYC correction requests |
| `GET /admin/collectors/history` | Admin | List recent approval and rejection decisions |
| `PATCH /admin/collectors/{id}/registration` | Admin | Accept or decline the initial signup/contact review |
| `PATCH /admin/collectors/{id}/verify` | Admin | Approve, decline, or request changes to submitted KYC |
| `GET /admin/overview` | Admin | Read daily pickup, weight, and payout totals |
| `GET /admin/pickups/history` | Admin | Read platform pickup history in 10-item pages |
| `DELETE /admin/pickups/{id}` | Admin | Soft-remove a scheduled pickup that has not started; action is audited automatically |
| `POST /admin/pickups/{id}/purge` | Admin | Permanently delete a pickup and linked wallet/dispute rows; reverse its ledger amount |
| `GET /admin/users` | Admin | List up to 100 non-admin accounts and their suspension state |
| `PATCH /admin/users/{id}/suspension` | Admin | Suspend or restore a non-admin account; suspension requires a reason |
| `DELETE /admin/users/{id}/purge` | Admin | Permanently delete a non-Admin account and its owned pickups, disputes, wallet entries, and KYC |
| `GET /admin/moderation/history` | Admin | Read recent account and pickup moderation actions |
| `GET /admin/disputes` | Admin | List disputes |
| `DELETE /admin/disputes/{id}/purge` | Admin | Permanently delete a dispute only; preserve its pickup and wallet |
| `PATCH /admin/disputes/{id}/resolve` | Admin | Resolve a dispute |

### Fields used by the latest frontend update

- `GET /v1/admin/overview` returns daily totals (`today_pickups`, `today_kg`, `today_payouts_formatted`). Disputes and their evidence are returned separately by `GET /v1/admin/disputes`.
- `PATCH /v1/admin/rates` takes `{ "rates": [{ "material": "PET", "rate_per_kg": 500 }] }`; each rate must be a whole number of zero or more. It returns `{ "updated": true, "rates": [...] }`.
- `POST /v1/collectors/kyc/files/{kind}` accepts `kind` values `id-document`, `selfie`, or `vehicle`; send the file bytes directly with the matching `Content-Type`. ID documents allow JPEG, PNG, WebP, or PDF; selfie and vehicle evidence allow JPEG, PNG, or WebP. Files are limited to 5 MB and stored in a private bucket under the authenticated collector's account. It returns `{ "path": "<private object path>" }`; submit that path in the KYC request, never an externally hosted URL.
- Apply `migrations/20261209_collector_two_stage_review.sql` after the existing collector KYC and verification-history migrations. New password and Google collector signups start with `registration_status: PENDING`; only Admin acceptance unlocks the KYC upload and submission routes. Existing collectors with submitted or reviewed KYC are preserved as accepted at the first gate; unfinished legacy collector signups enter the signup-review queue.
- `PATCH /v1/admin/collectors/{id}/registration` takes `{ "action": "APPROVE" }` or `{ "action": "REJECT", "reason": "..." }`. A contact phone must exist before signup can be accepted. This is an Admin review of the supplied number, not SMS ownership verification; `phone_verified` is not set by this action.
- `POST /v1/collectors/kyc` requires `nin_number` (exactly 11 digits), `id_doc_type`, `id_doc_path`, `live_selfie_path`, `vehicle_plate_number`, `vehicle_photo_path`, `guarantor_name`, `guarantor_phone`, and `guarantor_relationship`. The plate is typed text. All three file paths must have been uploaded by the same account, and the collector's initial signup review must be approved.
- `GET /v1/collectors/profile` returns `has_phone`, `phone_verified`, `registration_status`, `registration_reason`, `kyc_status`, `kyc_review_status`, `kyc_review_reason`, and `badge_id`. SMS verification and an NIMC lookup are not configured; the phone and NIN are manually reviewed by Admin.
- `GET /v1/collectors/profile` also returns `vehicle_make_model`, `vehicle_color`, `vehicle_plate_number`, `plate_color`, ID type, guarantor details, `kyc_revision`, and `nin_last_four`; it never returns the full NIN. The collector's vehicle photo URL is signed for ten minutes and remains private.
- `GET /v1/admin/collectors/pending` returns both signup reviews and submitted KYC reviews. The Admin page displays these in separate sections: initial signup/contact decisions and submitted identity/vehicle KYC decisions. Submitted KYC rows include private evidence links signed for ten minutes; approval remains disabled when required evidence cannot be opened.
- `PATCH /v1/admin/collectors/{id}/verify` takes `{ "action": "APPROVE" }`, `{ "action": "REJECT", "reason": "..." }`, or `{ "action": "REQUEST_CHANGES", "reason": "..." }`. A changes request unlocks the collector's form for correction and resubmission. Both review stages are recorded in `GET /v1/admin/collectors/history` with decision time, Admin name, stage, reason, and badge when applicable.
- `migrations/20261209_collector_two_stage_review.sql` also widens older KYC text columns to prevent valid NIN, vehicle plate, and guarantor details from failing with PostgreSQL `22001` (value too long).
- `GET /v1/collector/summary` reports completed pickup count, collected kilograms, open jobs, and the five most recent completed jobs for the authenticated approved collector. The backend does not track collector earnings, so this screen reports activity instead of inventing an earnings balance.
- `POST /v1/collector/pickups/{id}/scale-photo` accepts JPEG, PNG, or WebP bytes for the authenticated collector's ARRIVED pickup and returns `{ "path": "<private object path>" }`. `POST /v1/collector/pickups/{id}/weigh` requires `scale_photo_path` when `householder_present` is false; it rejects arbitrary URLs and paths from another account or pickup. Admin dispute responses expose a ten-minute signed link for this evidence.
- `PATCH /v1/admin/collectors/{id}/verify` takes `{ "action": "APPROVE" }`, `{ "action": "REJECT", "reason": "..." }`, or `{ "action": "REQUEST_CHANGES", "reason": "..." }`. The ID is the collector's user ID. Only `PENDING` applications can be reviewed; stale decisions return `409`. Approval returns `kyc_status` and `badge_id`.
- Approved collectors can resubmit current KYC details with fresh private evidence. This moves the application back to `PENDING` and pauses pickup actions while Admin reviews the new revision. The review queue labels revisions above 1 as updated; approval history records the revision number.
- Collector phone changes through `PATCH /v1/users/profile` and confirmed email changes through the email-change endpoints requeue the first Admin contact review. Collectors cannot perform pickup actions until the contact review and KYC review are both approved.
- `migrations/20261210_collector_profile_security.sql` adds vehicle make/model, KYC revision tracking, and hashed one-time email-change requests. Apply after `migrations/20261208_collector_kyc_uploads.sql`, `migrations/20261208_collector_verification_history.sql`, and `migrations/20261209_collector_two_stage_review.sql`.
- `migrations/20261210_collector_vehicle_colors.sql` adds optional vehicle and plate color fields used by KYC submission, the Admin review queue, and the Collector's own profile.
- `migrations/20261210_user_email_length.sql` widens `users.email` to 254 characters so the database matches the validation limit used by password signup, Google signup, and email changes. Apply before deploying the matching auth code.
- `PATCH /v1/users/profile` saves submitted name, address, and phone fields directly to `users`; Collector phone changes reset phone ownership status and requeue the first Admin contact review. Email remains on the separate confirmation flow.
- `GET /v1/admin/disputes` returns `disputes` with `id`, `pickup_id`, `reason`, `admin_resolution`, `adjusted_payout`, `created_at`, `weights_json`, `total_kg`, `total_payout`, `scale_photo_url`, `householder_present`, and `collector_id`.
- Admin moderation requires applying `migrations/20261209_admin_moderation.sql` before deploying. `PATCH /v1/admin/users/{id}/suspension` accepts `{ "is_suspended": true, "reason": "..." }` to suspend or `{ "is_suspended": false }` to restore. Admin accounts and the current Admin account cannot be suspended through this route. Suspended users are denied access by authenticated routes and receive a clear message at password and Google sign-in.
- `DELETE /v1/admin/pickups/{id}` needs no reason field. It soft-removes only pickups still in `SCHEDULED` status, retaining the record and writing an automatic audit entry. In-progress and completed pickups cannot be soft-removed. Removed pickups disappear from household and collector operational views but remain visible in Admin pickup history.
- `POST /v1/admin/pickups/{id}/purge` needs no reason or typed confirmation field; the Admin UI asks for one clear confirmation. It permanently deletes a selected pickup and its disputes, removes linked wallet ledger rows, and reverses their net amount transactionally. It refuses if a completed payout has no ledger row or reversal would make a balance negative. The action is audited and private scale evidence cleanup is attempted after commit.
- `DELETE /v1/admin/disputes/{id}/purge` needs no reason or typed confirmation field; the Admin UI asks for one clear confirmation. It deletes only the selected dispute and records an audit event; the pickup and wallet remain unchanged.
- `DELETE /v1/admin/users/{id}/purge` needs no reason or email field. Any non-Admin account can be deleted directly; the Admin UI asks for confirmation. It deletes owned pickups, disputes, wallet entries, profile/KYC records, reverses linked payouts for any other wallet owner, and unassigns that collector from other users' pickups. It writes a durable audit action and attempts to remove private avatar/KYC/evidence files. It refuses unsafe ledger links and wallet reversals that would go negative. It never deletes an Admin account or material rates. Suspension still requires a reason.
- Apply `migrations/20261210_admin_test_data_purge.sql` after `migrations/20261209_admin_moderation.sql` before deploying these purge routes. Permanent purge actions are for records confirmed to be disposable test data; Table Editor deletes do not apply the wallet reversal or audit logic.
- `GET /v1/admin/moderation/history` lists recent suspension, restoration, and pickup removal actions with the acting Admin, target, reason, and time.
- `PATCH /v1/admin/disputes/{id}/resolve` takes an `action` of `APPROVE`, `ADJUST`, or `SUSPEND`; `ADJUST` also requires a whole-number `adjusted_payout` of zero or more. It returns `dispute_id` and `admin_resolution`.
- `GET /v1/rates` returns `{ "rates": [...] }`. `GET /v1/pickups/dashboard` includes the next pickup's `collector_name` and `collector_badge_id` when a collector is assigned, plus the live `rates` list.

Admin paths require an `ADMIN` JWT. Household dashboard paths require a `HOUSEHOLD` or `ESTATE` JWT.

### Email/password and profile routes

These routes are available in GitHub `Production` at commit `e39b681` and are called by the frontend shared API client.

| Method and path | Permission | Purpose |
| --- | --- | --- |
| `POST /auth/signup` | Public | Email/password registration |
| `POST /auth/login` | Public | Email or phone/password login |
| `PATCH /users/profile` | Household, Estate, Collector | Update profile; Collector can add or correct a contact phone |
| `GET /users/profile` | Any authenticated role | Read the caller's profile and signed avatar URL |
| `PUT /users/profile/avatar` | Any authenticated role | Upload or replace the caller's private profile avatar |

`PUT /v1/users/profile/avatar` sends the image bytes directly as the request body, with `Content-Type: image/jpeg`, `image/png`, or `image/webp`; it does not use multipart form data or a client-supplied object path. Success returns `{ "profile_image_url": "<one-hour signed URL>" }`. `GET /v1/users/profile` returns the caller's safe profile fields and the current signed URL (or `null`). Only the authenticated user's own avatar path is read or replaced.

## Expected user flows

1. A user signs in with Google, chooses an allowed account role, then saves a household/estate profile with `PATCH /users/onboarding`.
2. Household/estate screens call `GET /pickups/dashboard` and `GET /rates`; users can pause, skip one scheduled slot, or schedule a one-off pickup.
3. A collector signs up with a contact number, completes the KYC application, then sees a pending status. Admin signs in separately to review and approve or reject the application. Only approved collectors can view map pins, update pickup status, and submit weights.
4. Weighing credits the household wallet before user confirmation. The household then sends `THUMBS_UP` or `THUMBS_DOWN`; a thumbs-down creates a dispute for admin review.
5. Admins review KYC, change rates, inspect daily totals/disputes, and resolve disputes.

The frontend uses a shared browser client for household, collector, and admin routes. Collection confirmation, success, collector dispatch, and weighing screens load data from the dashboard, rates, map-pin, status, and weigh routes listed above. The profile and password routes, collector status and KYC routes, and Admin review routes listed above are present on the inspected `Production` branch. This web integration does not provide the PRD's native Android collector app.

## Behavior and scope caveats

- On remote backend commit `e39b681`, `GET /collector/map-pins` also returns materials and the household's load photo. The current local backend change removes those fields and keeps only pickup ID, coordinates, address, schedule, and status; the address is retained as the operational destination. This privacy change takes effect in the hosted app only after the backend commit is pushed and deployed.
- Profile avatars use private Supabase Storage objects and expiring signed URLs. The one-off pickup and conditional weigh-photo fields still accept URL references only; the API does not upload or verify those photos. The PRD's camera-only and Cloudinary ≤300 KB rules are not enforced by those flows.
- Starting a route stores a notification message containing collector name and badge; a collector photo is not part of that notification response. Dashboard data includes the badge, but not a photo URL.
- Weighing returns integer Naira payout and wallet balance is represented as Naira. The PRD equates one point to one Naira, but the backend has no explicit points field, points ledger, or redemption endpoint. Payment-provider cash-out is explicitly post-MVP.
- Payout code rounds each material's `weight * rate` before summing. The PRD describes the sum of each weight times its rate; the rounding rule should be agreed and documented before financial use.
- One-off pickup creation requires a future date and `load_photo_url`; the frontend compresses a selected image and sends it as a data URL, stored in the pickup row. It does not accept an address because the backend associates the pickup with the authenticated user's saved profile. Confirm the deployed column can store the resulting text before release.
- Collector NIN handling is manual only. The app does not contact NIMC/NINAuth or validate that the submitted identity belongs to the collector. Obtain the appropriate NIMC/partner authorization and user consent before adding automated checks.
- The backend repository has no database schema or seed script checked in. The API assumes tables such as `users`, `pickups`, `material_rates`, `collector_profiles`, `wallet_transactions`, `notifications`, and `disputes` already exist.

## Team decisions still needed

- Database migration files are checked into the backend branch, but this contract cannot prove which have been applied to the deployed Supabase project. Check that project's schema before deploying a migration-dependent backend change.
- The hosted frontend uses `https://recycleconnect-api-2gmy.onrender.com`; the PRD's `https://api.recycleconnect.ng/v1` remains a separate target URL and is not the configured API base.
- Confirm email/password signup remains in scope. The MVP source specifies Google sign-in; email/password was added separately by request (see [`BACKEND-PARITY.md`](BACKEND-PARITY.md)).
- Keep Google token audience verification enabled; the deployed frontend and backend must use the same OAuth web client ID and the Vercel origin must be authorized in Google Cloud.
- The one-off pickup photo is sent as a compressed data URL and stored in the pickup row, unlike KYC and scale evidence, which use private Storage uploads. Confirm this remains acceptable for the MVP's storage and privacy requirements.
- The backend validates uploaded image types and ownership, but cannot prove that a photo was captured live by a camera.
- Confirm the payout rounding rule before using the wallet for real payment settlement.
- Confirm response fields for raw `user` objects against the deployed database schema; the base schema is not checked into the backend repository.

