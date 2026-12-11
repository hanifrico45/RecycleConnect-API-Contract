# RecycleConnect API Contract

This is a standalone API contract repository for the existing RecycleConnect frontend and backend. It contains the API guide and integration notes only; it does not contain or replace either application. The frontend and backend remain in their own repositories.

## Connected project repositories

- Frontend: [ateelabo/recycleconnect](https://github.com/ateelabo/recycleconnect)
- Backend: [Ogundana-ST/capstone-project-backend](https://github.com/Ogundana-ST/capstone-project-backend)

[`API-GUIDE.md`](API-GUIDE.md) is the working API agreement and explains authentication, roles, errors, workflows, and implementation caveats. [`MVP-TRACEABILITY.md`](MVP-TRACEABILITY.md) distinguishes implemented, partial, missing, and frontend-only work. [`BACKEND-PARITY.md`](BACKEND-PARITY.md) records which contract routes are implemented by the linked backend.

## Current project responsibilities

- Frontend repository: static HTML, CSS, and browser JavaScript (Tailwind CSS CLI). It contains a shared API client and wired household, collector, and admin screens. The latest collection and collector screens read from the existing API routes.
- Backend repository: Node.js, Express, PostgreSQL through `pg`, Google ID-token verification, and JWT bearer tokens.
- This repository: API agreement and MVP traceability only.

The repositories do not currently share generated code or runtime dependencies. The API uses JSON over HTTP. The backend's local development port defaults to `3000`; the PRD names `https://api.recycleconnect.ng/v1` as a target base URL, but that deployment has not been verified here.

## Contract status

This snapshot was checked against backend `Production` at commit `e39b681` and frontend `main` at commit `da35f8d` on 10 December 2026. The contract remains documentation; it does not contain either application's code. Route availability describes the backend branch. Supabase migration state and Render environment values must be checked in those services separately.

Supabase hosts PostgreSQL and private media storage. The backend uses the `pg` driver and server-only Storage credentials; it issues its own JWTs rather than using Supabase Auth. The backend branch declares `db:setup`, but the referenced `scripts/setup-db.js` is not tracked, so this npm command does not bootstrap the schema. Use the SQL migrations in the backend repository and verify their state in the intended Supabase project.

## Updating this contract

1. Compare any proposed change with the MVP traceability document and both application repositories.
2. Mark each endpoint as implemented only after confirming it exists on the target backend branch.
3. Update `API-GUIDE.md` and the traceability notes in the same review.
4. Get frontend and backend review for changes to paths, payloads, roles, or state transitions.

This API contract is maintained in its own repository, separate from the frontend and backend repositories.

