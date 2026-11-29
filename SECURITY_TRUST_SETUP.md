# Authentication and campaign trust setup

## Required Eclipse environment

Set the same `JWT_SECRET` (at least 32 random characters) in the Eclipse Run Configurations for `auth-service`, `api-gateway`, `campaign-service`, `contribution-service`, and `payment-service`. Internal service calls use that same secret by default, so existing Eclipse configurations keep campaign/payment callbacks working. You can optionally set one matching `INTERNAL_SERVICE_TOKEN` in the contribution, campaign, and payment services to use a separate internal credential.

For PostgreSQL, set the datasource variables separately in each service's Eclipse Run Configuration:

| Service | `SPRING_DATASOURCE_URL` example |
| --- | --- |
| Auth | `jdbc:postgresql://localhost:5432/venture_auth` |
| Campaign | `jdbc:postgresql://localhost:5432/venture_campaign` |
| Contribution | `jdbc:postgresql://localhost:5432/venture_contribution` |
| Payment | `jdbc:postgresql://localhost:5432/venture_payment` |

Also set `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`. The PostgreSQL JDBC driver is included; the existing MySQL driver and fallback settings remain for compatibility. Create these PostgreSQL databases before starting the services. Hibernate's existing `ddl-auto: update` adds the new verification, evidence, history, report, and update tables and columns without dropping existing rows. For an explicit PostgreSQL migration, run `database/postgresql-campaign-trust.sql` against `venture_campaign` before starting Campaign Service. The existing `database/init.sql` is MySQL-specific and is not used to initialize PostgreSQL.

Administrators are provisioned by assigning `ADMIN` to a trusted existing account in the Auth database. Public registration continues to accept only the existing `BACKER` and `CREATOR` roles.

## JWT checks in Postman

Use the existing VentureSeed collection and gateway base URL `http://localhost:8080`.

1. Register through `POST /api/auth/register`, using a unique email, password of at least eight characters, full name, a ten digit phone number, and role `CREATOR` or `BACKER`.
2. Log in through `POST /api/auth/login`. The response contains `access_token` and a public user object, never the password or password hash.
3. Send `Authorization: Bearer <access_token>` to protected routes. `GET /api/auth/me` requires a valid token.
4. For a protected request, remove the token and then try malformed, expired, and signature-tampered values. Each should return 401. A valid token for the wrong role, such as `BACKER` on `POST /api/campaigns`, should return 403. A `CREATOR` token can create a campaign.
5. Repeat a protected call directly against a service port, such as `http://localhost:8082/campaigns`, with no token. Protected operations should return 401 even when bypassing the gateway. Public campaign reads remain available.

## Campaign verification and reports

Creators submit the campaign's existing details for review using `POST /api/campaigns/{id}/verification-submission`; no extra form or evidence is required. Supporting evidence can still be submitted where appropriate and is visible only to the creator and administrators. The public `GET /api/campaigns/{id}/evidence` returns category and submission date only.

Admins review the queue at `GET /api/campaigns/admin/verification` and approve or reject with `POST /api/campaigns/admin/{id}/verification-decision`. Approval requires complete campaign information; supporting evidence is optional. Rejections require a reason. Decision history is available at `GET /api/campaigns/{id}/verification-history`.

Signed in users submit private reports through `POST /api/campaigns/{id}/reports`. Admin review uses `GET /api/campaigns/admin/reports` and `POST /api/campaigns/admin/reports/{reportId}/decision`; a confirmed fraud finding additionally requires a resolved report, a moderation reason, and recorded evidence. Reports by themselves never mark a campaign fraudulent.

Campaign owners post public progress updates through `POST /api/campaigns/{id}/updates`. Backers can read the public trust summary at `GET /api/campaigns/{id}/trust` and campaign updates at `GET /api/campaigns/{id}/updates`. The frontend exposes these actions on campaign details and provides an Admin Review page at `/admin/review`.

Creator identity verification is not implemented, and the UI explicitly says so. Evidence is submitted as private descriptions and HTTPS references; this change does not upload or independently verify identity documents.
