# Fintech Payment & KYC Platform (Skeleton)

Microservices for payments, onboarding (KYC), and transactions with event-driven architecture.

## About These Templates
This is a production-style skeleton to kickstart development.
- Spring Boot services expose `/api/health`
- Dockerfiles for containerization
- `docker-compose.yml` for local orchestration (DB, Kafka if included)
- MIT license and a sensible `.gitignore`


### Services
- gateway-api
- user-service
- kyc-service
- payment-service
- txn-service

**Run**
```bash
docker compose up --build
curl http://localhost:8080/api/health  # gateway-api
```
