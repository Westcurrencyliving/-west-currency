# West Currency Business Platform — Backend Foundation

This replaces the NEXUS branding with **West Currency** and adds a real backend foundation for multi-tenant accounts and subscription management.

## Included
- TypeScript + Express API.
- PostgreSQL data model using Prisma.
- Organisations (client tenants), users and role definitions.
- Password hashing (bcrypt) and signed JWT login.
- Platform-owner/admin protected endpoints.
- Client subscription, package and add-on records.
- Billing cycle fields, invoice/payment records and audit events.
- Sample KSh catalogue seed data.
- Payment endpoints deliberately fail closed until provider integrations are completed.

## Run locally
Requirements: Node.js 20+, PostgreSQL 14+.

1. Copy `.env.example` to `.env`.
2. Set a real PostgreSQL `DATABASE_URL`.
3. Set `JWT_SECRET` to a cryptographically random value of at least 32 characters.
4. Set `SEED_OWNER_PASSWORD` to a strong password (at least 12 characters) and optionally `SEED_OWNER_EMAIL`.
5. Install and initialise:

```bash
npm install
npx prisma generate
npx prisma migrate dev --name initial
npm run db:seed
npm run dev
```

Health check: `GET http://localhost:4000/api/health`.\n\nConnected portal: open `http://localhost:4000/portal.html` after starting the API. The older `index.html` remains the offline interactive prototype; `portal.html` is the API-connected account/admin portal.

## Main API routes
- `POST /api/auth/login`
- `GET /api/me`
- `GET /api/plans`
- `GET /api/admin/summary` (platform admin only)\n- `GET /api/organisations` (platform admin only)
- `POST /api/organisations` (platform admin only)
- `GET /api/client/summary` (client tenant)\n- `GET /api/organisations/:id/invoices` (own tenant or platform admin)\n- `POST /api/organisations/:id/invoices` (platform admin only)
- `GET /api/subscription` (client tenant)
- `PUT /api/organisations/:id/subscription` (platform admin only)
- `POST /api/payments/manual-record` (platform admin only; creates pending record)
- `POST /api/payments/mpesa/stk-push` (disabled until integration is completed)
- `POST /api/payments/card/checkout` (disabled until integration is completed)

All protected routes require `Authorization: Bearer <token>`.

## Important security and production notes
- This is a backend foundation, not a production-ready SaaS launch. It has not been deployed, penetration-tested, load-tested or independently audited.
- Before production, add rate limiting, login throttling, password reset, MFA for privileged accounts, refresh-token/session revocation, email verification, secure cookie strategy where appropriate, CSRF protection if cookie auth is used, structured logs, secrets management, automated backups, monitoring and alerting.
- Tenant scoping must be reviewed for every future endpoint. Never trust a tenant ID supplied by a client user; derive it from the authenticated user's organisation membership.
- Add server-side checks that a client can only read/update its own organisation's subscription. Platform owner actions must be audited.
- Implement Daraja STK Push using official Safaricom documentation, callback authenticity/validation, idempotency, transaction reconciliation and duplicate callback protection. Do not treat a browser redirect or client-supplied screenshot as proof of payment.
- Implement card payments through a selected PCI-compliant hosted checkout provider and verify signed webhooks. Do not store card numbers or CVV.
- M-Pesa and card collection are not active in this version. Merchant credentials and onboarding are required; no live payment can be processed.
- Define invoice numbering, taxes, refunds, renewals, grace periods, dunning and subscription suspension rules with an accountant/legal adviser before billing clients.
- Apply Kenya Data Protection Act 2019 / ODPC obligations: notices, lawful basis, data minimisation, access controls, retention/deletion, data-subject requests, processor contracts and breach response.
- Hardware, CCTV, POS, QR/RFID and customer ordering integrations remain separate implementation work.
- All prices in the seed file are illustrative demo assumptions, not approved commercial quotations.

## Next implementation milestones
1. Complete secure admin/client web interface against these APIs.
2. Finish tenant isolation tests and automated test suite.
3. Complete Safaricom Daraja sandbox STK Push and callback workflow.
4. Select and integrate a card provider after merchant account approval.
5. Build invoices, renewals, payment reconciliation and subscription lifecycle.
6. Deploy to managed hosting with PostgreSQL, TLS, backups and monitoring.
7. Add device/edge-agent registration and vendor integrations.


## Managed hosting preparation
See `DEPLOYMENT.md` for the Render + managed PostgreSQL deployment runbook. A temporary Render URL is used first; custom domain can be attached later. `Dockerfile`, `render.yaml`, `.dockerignore`, and the initial SQL migration are included. This prepares deployment but does not provision cloud resources or activate payment processing.

Security note: the initial connected portal uses inline CSS/JavaScript, so Helmet CSP is temporarily disabled to allow it to render. Implement nonce/hash-based Content-Security-Policy and complete a security review before production or before storing real client data.
