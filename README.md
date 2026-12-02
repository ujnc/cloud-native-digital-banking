# Cloud-Native Digital Banking

A Java 17 / Spring Boot portfolio demo for account REST APIs, persistence, container packaging, Kubernetes deployment configuration, and health monitoring.

## Included
- Create, retrieve, and list demo accounts.
- Deposit operation with positive-amount validation.
- Spring Data JPA with in-memory H2 for local development.
- Multi-stage Dockerfile and Kubernetes Deployment/Service manifests.
- Actuator health endpoint for Kubernetes probes.

## Run locally
```bash
mvn spring-boot:run
```

Create an account:
```bash
curl -X POST http://localhost:8080/api/accounts -H 'Content-Type: application/json' -d '{"customerId":"demo-customer-1","accountType":"CHECKING","currency":"USD"}'
```

Use the returned ID to deposit:
```bash
curl -X POST http://localhost:8080/api/accounts/ACCOUNT_ID/deposit -H 'Content-Type: application/json' -d '{"amount":125.50}'
```

Build the image with `docker build -t ujnc/cloud-native-digital-banking:latest .`. Update the image name in `k8s/deployment.yaml` for your registry before deploying.

## Interview discussion / future extensions
This repository currently demonstrates a single deployable service and Kubernetes packaging. A realistic next step is to split customer, account, and transaction capabilities into independently deployable services, then add API Gateway, OAuth2, Kafka events, PostgreSQL, externalized secrets, tracing, and infrastructure-as-code.

**Disclaimer:** Educational demo only. It has no real customer accounts, authentication, authorization, double-entry ledger, or production-grade financial controls. Use synthetic data only.