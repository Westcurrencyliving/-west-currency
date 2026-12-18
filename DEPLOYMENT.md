# West Currency — managed deployment preparation

## Hosting choice
Prepared for Render managed web hosting + managed PostgreSQL. Render will provide a temporary
`*.onrender.com` address. No custom domain is required for the first deployment.

## Deployment through Render Blueprint
1. Create a private Git repository and upload this project (do not upload `.env`, credentials,
   customer data, or any secrets).
2. Create a Render account and connect the repository.
3. In Render, choose **New > Blueprint** and select the repository containing `render.yaml`.
4. Review the web service and PostgreSQL database resources and the current charges before
   approving creation. Pricing and plan availability can change.
5. Render will create a managed PostgreSQL database and web service. The blueprint generates
   `JWT_SECRET`; the database URL is injected from the managed database.
6. In the web service environment, add `SEED_OWNER_EMAIL` and a unique `SEED_OWNER_PASSWORD`
   (at least 16 characters). Do not share this password in chat or commit it to source control.
7. Deploy. Confirm `/api/health` reports `{"service":"West Currency Platform API","status":"ok"}`.
8. The temporary URL is shown in the Render service dashboard. Open `<temporary-url>/portal.html`.

## IMPORTANT: seed the platform owner once
The current seed script is an operator-run command. After first deployment, use Render Shell (or a
one-off job with the same environment) and run:
`npm run db:seed`
Then remove `SEED_OWNER_PASSWORD` from the service environment after the account has been created.
Do not enable public self-registration.

## Current readiness limits
- This package prepares a managed deployment; it does not create a Render account, approve charges,
  push code to a Git repository, or deploy the service on the user's behalf.
- Payment collection remains disabled. M-Pesa Daraja credentials, Safaricom merchant onboarding,
  callback verification, idempotency, reconciliation and sandbox tests are still required.
- Card payments remain disabled until a provider and merchant account are selected and signed
  webhooks are implemented.
- No live CCTV, NVR, POS, QR/RFID, ordering or edge-agent integrations are included in this backend.
- The portal is a first admin/client workflow, not yet a fully tested commercial application.
- Before real customer data is used, perform independent security review, tenant-isolation tests,
  backups/restore drill, rate limiting, MFA, password reset, monitoring and privacy compliance work.

## Temporary URL and later custom domain
Use the temporary `onrender.com` URL first. Later add a custom domain in Render, update DNS records
as instructed by Render, and update `CORS_ORIGIN` to the final HTTPS domain. Do not hardcode the
temporary hostname into client apps.

## Pre-launch checklist
- [ ] Private source repository connected
- [ ] Managed database and web service provisioned
- [ ] Platform owner seeded securely
- [ ] Health endpoint verified
- [ ] Portal login tested
- [ ] Organisation creation tested
- [ ] Subscription assignment and invoice preview tested
- [ ] Cross-tenant access tests passed
- [ ] Database backup and restore tested
- [ ] Security and privacy review completed
- [ ] Payment integrations tested before accepting money
