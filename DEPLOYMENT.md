# Deployment

## Local demo
Run MySQL with Docker, then start Eureka, services and Gateway.

## Dockerizing
Each service can be packaged with:
`mvn clean package -DskipTests`

Create a JRE 17 container for each jar and expose its service port.

## Cloud
For a college demo, one VM can host:
- Eureka
- Gateway
- Auth
- Campaign x2
- Contribution
- Payment
- MySQL

Run two Campaign Service instances with different ports. Eureka registration plus
`lb://CAMPAIGN-SERVICE` gives client-side load balancing.

For a real production deployment use managed MySQL, HTTPS, secret storage,
container orchestration, centralized logs/metrics, and a real payment provider.
