# VentureSeed PS042 — Real-Time Microservices Crowdfunding Engine

This package provides the backend architecture for the VentureSeed frontend prototype:
- Eureka Service Discovery
- Spring Cloud API Gateway
- JWT authentication + BCrypt passwords
- Role-based access: BACKER / CREATOR / ADMIN
- Campaign Service
- Contribution Service
- Payment Service with safe mock payment processing
- OpenFeign inter-service communication
- Spring Cloud LoadBalancer
- STOMP/WebSocket real-time campaign updates
- PostgreSQL database per service
- Docker Compose
- Postman collection
- A Base44-compatible frontend API adapter

## Services

| Service | Port |
|---|---:|
| Eureka Server | 8761 |
| API Gateway | 8080 |
| Auth Service | 8081 |
| Campaign Service | 8082 |
| Contribution Service | 8083 |
| Payment Service | 8084 |

## Quick start

### 1. Configure secrets and start PostgreSQL

Install Java 17+, Maven 3.9+, and Docker Desktop.

Set the same values in each PowerShell terminal used to start a backend service:

```powershell
$env:DB_PASSWORD = "your-postgres-password"
$env:JWT_SECRET = "a-random-secret-at-least-32-bytes-long"
$env:INTERNAL_SERVICE_TOKEN = "a-separate-random-internal-token"
$env:JWT_ISSUER = "ventureseed-auth"
```

Do not commit these values. The JWT secret and internal token must match across backend service terminals. Start the PostgreSQL databases:

```powershell
docker compose up -d postgres
```

The datasource password is read from `DB_PASSWORD`; the JWT signing key, issuer, and internal-service token use `JWT_SECRET`, `JWT_ISSUER`, and `INTERNAL_SERVICE_TOKEN`. `EUREKA_SERVER_URL` defaults to the local registry URL, and `EUREKA_INSTANCE_HOSTNAME` defaults to `localhost`; override both for other hosts.

Start each module in a separate terminal, in this order:
1. eureka-server
2. auth-service
3. campaign-service
4. payment-service
5. contribution-service
6. api-gateway

In each service directory, run:

```powershell
mvn spring-boot:run
```

Open:
- Eureka: http://localhost:8761
- Gateway: http://localhost:8080

### 2. Frontend

Your existing React/Vite screens already call `base44.entities.*` and `base44.auth.*`.
Replace your current `src/api/base44Client.js` with:

`frontend-integration/base44Client.js`

Set:

```env
VITE_API_BASE_URL=http://localhost:8080
```

The adapter keeps the existing frontend calling style while routing requests to the Spring microservices.

### 3. Demo flow

Register:
POST /api/auth/register

Login:
POST /api/auth/login

Create campaign with CREATOR JWT:
POST /api/campaigns

Contribute with BACKER JWT:
POST /api/contributions

The Contribution Service:
1. validates the campaign
2. calls Payment Service
3. creates the contribution
4. calls Campaign Service to update the aggregate
5. Campaign Service broadcasts a WebSocket event

The campaign details page can therefore update without refresh.

## Social links

Creators can optionally add a public GitHub repository (`https://github.com/{owner}/{repository}`) and LinkedIn article (`https://www.linkedin.com/pulse/...`) while creating a campaign. The service validates these URLs and returns them as `githubUrl` and `linkedinArticleUrl` in campaign responses.

## Tests

Run backend tests from each module directory with `mvn test`. Auth includes an H2-backed registration/login/profile integration test, and campaign tests cover controller operations and social-link validation. In the frontend directory, run `npm test` for API contract tests and `npm run build` for the production bundle.

## Demo payment

Payments are intentionally mocked. No real money is moved.

Supported demo methods:
- UPI
- CARD
- NET_BANKING
- WALLET

Any normal positive amount succeeds unless the request explicitly sends:
`"forceFailure": true`

## WebSocket

Connect to:

`ws://localhost:8080/ws`

Subscribe to:

`/topic/campaign/{campaignId}`

Example event:

```json
{
  "type": "CONTRIBUTION_SUCCESS",
  "campaignId": 1,
  "contributionId": 12,
  "amount": 500,
  "currentAmount": 15500,
  "backersCount": 21,
  "backerName": "Demo User"
}
```

## Important

The uploaded frontend snippets show the existing UI is tightly coupled to the Base44 SDK. The adapter in this package preserves those calls so you do not need to rewrite every page. The supplied snippets use Campaign and Contribution list/get/filter/subscribe plus authentication, which are covered by the adapter.

For production, add an external payment provider, HTTPS, secret management, refresh-token rotation, rate limiting, persistent message broker, audit logging, and centralized observability.
