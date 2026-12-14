# BloodConnect

Community blood emergency platform built with Spring Boot microservices, Spring Cloud, MySQL, Kafka and React.

## Stack

- Java 21+
- Spring Boot 4.1.1
- Spring Cloud 2025.1.3
- Spring Security
- JWT (JJWT)
- Spring Data JPA
- MySQL
- Kafka
- Eureka
- Spring Cloud Gateway
- React + Vite

## Architecture

React -> API Gateway :8080 -> Eureka-discovered services

Services:
- service-registry :8761
- api-gateway :8080
- auth-service :8081
- user-service :8082
- blood-request-service :8083
- matching-service :8084
- response-service :8085
- notification-service :8086

## Core flow

1. Register/login through Auth Service.
2. Auth returns JWT.
3. React sends JWT to API Gateway.
4. User can maintain an optional donor profile.
5. User creates a blood request for a patient location.
6. Matching Service finds available compatible donors within 5 km.
7. Blood request event is published to Kafka.
8. Notification Service consumes events and creates web notifications; email/SMS adapters are left as configurable integration points.
9. Donors accept/reject requests.
10. Requester can view donor responses.

## Important design

A person is not permanently a "requester" or "donor". Every authenticated account is a USER. A donor profile is optional and contains donor-specific data.

The patient's/request's latitude and longitude are used for matching. Donor exact location is not returned to requesters.

## Start locally

### 1. Infrastructure

Use `infrastructure/docker-compose.yml` to start MySQL and Kafka.

### 2. Services

Start in this order:
1. service-registry
2. auth-service
3. user-service
4. blood-request-service
5. matching-service
6. response-service
7. notification-service
8. api-gateway

### 3. Frontend

```bash
cd frontend/bloodconnect-ui
npm install
npm run dev
```

Frontend: http://localhost:3000

## API examples

Register:
POST http://localhost:8080/auth/register

```json
{
  "name": "Vamshi",
  "email": "vamshi@example.com",
  "password": "Password123"
}
```

Login:
POST http://localhost:8080/auth/login

Create donor profile:
POST http://localhost:8080/users/donor-profile

Create blood request:
POST http://localhost:8080/requests

See each service README for details.

## Notes

This repository is a development/reference implementation. Real SMS/email credentials, production secrets, HTTPS, rate limiting, audit logging, and external identity/notification providers must be configured before production deployment.


## Implemented workflow

- JWT authentication is validated at the API Gateway and the authenticated user ID is forwarded to downstream services.
- Donor profile create/update and availability management.
- Blood request creation, ownership checks, cancellation and request status updates.
- ABO/Rh compatible donor matching within 5 km, sorted by distance.
- Kafka events for requests, donor matches and donor responses.
- Web notifications with mark-as-read and donor accept/reject actions.
- React dashboard for authentication, donor profile, requests, matching, responses and notifications.

## Local run

1. Start Docker Desktop.
2. `cd infrastructure && docker compose up -d`
3. Start Eureka, then the remaining Spring Boot services in the order shown above.
4. `cd frontend/bloodconnect-ui && npm install && npm run dev`
5. Open `http://localhost:3000`.

For development, the default JWT secret and MySQL password are intentionally simple. Change them before any real deployment.
