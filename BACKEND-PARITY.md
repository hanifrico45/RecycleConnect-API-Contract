# Backend Repository Parity

This snapshot was compared with the tracked `Production` branch of [`Ogundana-ST/capstone-project-backend`](https://github.com/Ogundana-ST/capstone-project-backend) at commit `e39b681` on 10 December 2026. The local `Production` branch matched `origin/Production` at that commit. Route status below refers to code in that branch, not proof that every required Supabase migration or Render environment setting is applied.

The linked frontend repository is [`ateelabo/recycleconnect`](https://github.com/ateelabo/recycleconnect), branch `main` (local checkout `da35f8d`). The API contract is a separate documentation repository; it does not generate application code.

## Routes present on `Production`

All application routes are mounted under `/v1`; the health routes are `GET /` and `GET /health`.

| Area | Routes present |
| --- | --- |
| Authentication | `POST /auth/google`, `/auth/signup`, `/auth/login`, `/auth/admin/login`, `/auth/password/reset-request`, `/auth/password/reset`, `/auth/email/change-request`, `/auth/email/change-confirm`; `PATCH /auth/password` |
| User/profile | `GET /users/profile`; `PATCH /users/profile`, `/users/onboarding`, `/users/pause-toggle`; `PUT /users/profile/avatar` |
| Rates and household pickups | `GET /rates`, `/pickups/dashboard`, `/pickups/history`; `POST /pickups/one-off`, `/pickups/:id/confirm`; `PATCH /pickups/:id/skip` |
| Collector onboarding and KYC | `GET /collectors/profile`, `/collector/summary`, `/collector/history`, `/collector/map-pins`; `POST /collectors/kyc`, `/collectors/kyc/files/:kind`; `PATCH /collector/pickups/:id/status`; `POST /collector/pickups/:id/scale-photo`, `/collector/pickups/:id/weigh` |
| Admin | `GET /admin/users`, `/admin/moderation/history`, `/admin/collectors/pending`, `/admin/collectors/history`, `/admin/overview`, `/admin/pickups/history`, `/admin/disputes`; `PATCH /admin/users/:id/suspension`, `/admin/rates`, `/admin/collectors/:id/registration`, `/admin/collectors/:id/verify`, `/admin/disputes/:id/resolve`; `DELETE /admin/users/:id/purge`, `/admin/pickups/:id`, `/admin/disputes/:id/purge`; `POST /admin/pickups/:id/purge` |

The full permissions, payloads, and response details are in [`API-GUIDE.md`](API-GUIDE.md). Frontend calls use the shared `src/js/api.js` client and are implemented in `src/js/integration.js` and `src/js/admin-portal.js`.

## Collector map privacy

Remote commit `e39b681` still returns household materials and the load photo from `GET /v1/collector/map-pins`. The local backend and frontend changes in this task remove those fields; after that edit, the response and screen use only `pickup_id`, `lat`, `lng`, `address`, `scheduled_date`, and `status`. The address remains because a collector needs the destination to complete a pickup. Push and deploy the backend change before treating the reduced response as live.

## Database migrations and runtime setup

The `Production` branch contains migration files for password auth, avatars, shared Household/Estate roles, password reset, collector KYC uploads, badge sequence, collector review history and two-stage review, pickup evidence, Admin moderation/purge, email length, vehicle colors, and collector profile security. Apply the migrations to the intended Supabase project in their documented dependency order before relying on the corresponding database behavior. A migration file in Git does **not** prove it has been applied to Supabase.

The backend uses PostgreSQL through `pg` and Supabase Storage for private profile avatars, KYC evidence, and pickup scale photos. It issues its own JWTs; it does not use Supabase Auth. Storage requires the project `SUPABASE_URL` and a server-only secret/service-role key in Render. Collector phone and NIN review is manual; SMS and NIMC integration are not implemented. Password reset and email change require the matching token migrations and Resend environment settings. Admin has no password-reset route.

## Known repository limitation

On `Production`, `package.json` declares `db:setup` as `node scripts/setup-db.js`, but that script is not in the tracked branch. The database schema is not bootstrapped by that npm command; use the reviewed SQL migrations and existing project schema.
