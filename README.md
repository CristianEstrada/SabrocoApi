# Sabroco API — Spring Boot Starter

Java/Spring Boot application scaffold for a planned Sabroco API.

## Current scope

The repository contains the Spring Boot application entry point, Maven configuration, and a generated application-context test. Business endpoints, authentication, persistence, and SaaS tenant behavior are not implemented in this snapshot.

## Toolchain

- Java 17
- Spring Boot 3.5.6, as pinned in `pom.xml`
- Maven Wrapper
- Spring Web and Spring Boot Test

## Run locally

```bash
git clone https://github.com/CristianEstrada/SabrocoApi.git
cd SabrocoApi
./mvnw test
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd`.

## Development direction

Define the domain model and API contract before adding business endpoints. Add behavior-focused tests as the application grows. Dependency versions are preserved here; this documentation update does not certify compatibility or production readiness.
