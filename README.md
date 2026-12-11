# Spring Microservices Demo

A multi-module Spring Boot project demonstrating service discovery and API gateway routing across student and school services, with separate persistence technologies.

## Technology

- Java 17
- Spring Boot 3.0.2
- Spring Cloud 2022.0.1
- Spring Cloud Gateway
- Netflix Eureka
- MongoDB for the student service
- MySQL and Spring Data JPA for the school service
- RestTemplate for inter-service communication
- Maven

## Modules

| Module | Responsibility | Default port |
|---|---|---:|
| `service-registry` | Eureka registry | 8761 |
| `cloud-gateway` | API gateway and route forwarding | 8080 |
| `student-service` | Student API and MongoDB persistence | 8081 |
| `school-service` | School API and MySQL/JPA persistence | 8082 |

## Request flow

Clients call the gateway. The gateway forwards `/student/**` and `/school/**` requests to the corresponding discovered service. The student service also calls the school service through service discovery and RestTemplate.

## Student API examples

| Method | Path | Purpose |
|---|---|---|
| GET | `/student` | List students |
| GET | `/student/{id}` | Retrieve a student |
| POST | `/student` | Create a student |

Use the gateway base URL when testing routes through the edge service. Confirm DTO fields and exact response structures in the source.

## Run locally

1. Start MongoDB and MySQL.
2. Provide database credentials through environment variables or local untracked configuration.
3. Start `service-registry`.
4. Start `school-service` and `student-service`.
5. Start `cloud-gateway`.
6. Test the APIs through port `8080`.

Build modules with Maven from the repository root where the parent build is configured.

## Security and improvement notes

The source review found a MongoDB connection string containing credentials. Rotate any exposed credentials, remove them from Git history, and externalize configuration. Review permissive CORS settings and standardize error handling before deployment.

## Status

Portfolio learning project demonstrating gateway routing, service discovery, inter-service communication, and polyglot persistence. Validate builds and runtime configuration in your environment before production use.