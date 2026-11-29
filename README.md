# Appointment System Gateway

Reactive API gateway for the **Appointment System** microservices ecosystem, built with Spring Boot and Spring Cloud Gateway (WebFlux). It handles request routing, externalized configuration via Spring Cloud Config, OAuth2 security (resource server and client), and OpenAPI documentation (`appointment-api-gateway` v2.0.0).

## Tech Stack & Dependencies

* **Java:** 25
* **Spring Boot:** 4.1.2
* **Spring Cloud:** 2025.1.4 (`spring-cloud-starter-gateway-server-webflux`, `spring-cloud-starter-config`)
* **Security:** Spring Boot OAuth2 (`spring-boot-starter-oauth2-resource-server`, `spring-boot-starter-oauth2-client`)
* **API Documentation:** SpringDoc OpenAPI (`springdoc-openapi-starter-webflux-ui` 3.2.0)
* **Observability:** Spring Boot Actuator (`health`, `probes` with liveness & readiness states)
* **Utilities:** Lombok
* **Build & Code Quality:**
  * Maven (`spring-boot-maven-plugin`)
  * Checkstyle (`maven-checkstyle-plugin` 3.6.0 with `custom_check_style.xml` and `za.co:code-format:1.0.0`)
  * Spotless (`spotless-maven-plugin` 3.10.4 with Palantir Java Format 2.102.0 and POM sorting)

---

## Configuration Overview

* **Application Name:** `appointment-api-gateway` (`@project.artifactId@`)
* **Server Port:** `9001`
* **Config Server Import:** `configserver:http://localhost:8888`
* **Actuator Endpoints Exposed:** `/actuator/health`, `/actuator/health/liveness`, `/actuator/health/readiness`

---

## Prerequisites

* JDK 25+
* Maven 3.9+ (or Maven Wrapper)
* Access to internal Maven repository to resolve `za.co:code-format:1.0.0`
* Spring Cloud Config Server running at `http://localhost:8888`

---

## Environment Variables

Before starting the gateway, configure the following required environment variables:

| Variable | Required | Example Value | Description |
| :--- | :---: | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | Yes | `default` | Active Spring profile(s) for the API gateway. |
| `SPRING_CLOUD_CONFIG_LABEL` | Yes | `dev` | Git branch/label used by Spring Cloud Config Server to fetch the correct configuration. |

---

## Running the Application

### Windows (Command Prompt)
```shell
SET SPRING_PROFILES_ACTIVE=default
SET SPRING_CLOUD_CONFIG_LABEL=dev

mvn spring-boot:run
```

### Linux / macOS
```shell
export SPRING_PROFILES_ACTIVE=default
export SPRING_CLOUD_CONFIG_LABEL=dev

mvn spring-boot:run
```
