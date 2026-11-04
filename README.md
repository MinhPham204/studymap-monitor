# Spring Boot Admin Server

MeMap's dashboard for applications registered through Spring Boot Admin clients. HTTP port: **8095**, root context. Current manifests use **Java 21**, **Spring Boot 3.5.4**, and **Spring Boot Admin 3.4.4**.

This README was checked against workspace source on 2026-10-22.

## What the current service provides

The main class enables Spring Boot Admin. [application.yml](src/main/resources/application.yml) configures port 8095, application name `spring-boot-admin-server`, and DEBUG logging for `de.codecentric.boot.admin`.

[SecurityConfig.java](src/main/java/com/memap/adminserver/config/SecurityConfig.java) permits all requests and disables CSRF. There is no configured login, Keycloak integration, application database, discovery server, persistence backend, or alerting integration in this repository.

The dashboard displays health and the Actuator capabilities actually exposed by each registered client. Metrics, logger controls, environment views, heap/thread dumps, request history, or scheduled-task views depend on client dependencies, endpoint exposure, and access permissions. This repository does not enable those endpoints on clients or implement its own HTTP tracing/task management.

The server does not automatically register every process in StudyMap. In particular, frontends and Hocuspocus are not Spring Boot Admin clients. Gateway currently has no Admin client dependency/configuration, so it is not automatically registered either.

## Run

With Java 21, from this repository directory:

```powershell
./mvnw.cmd spring-boot:run
./mvnw.cmd package -DskipTests
```

On Unix use `./mvnw`. No PostgreSQL, MongoDB, Redis, or Keycloak instance is required for this server itself.

Open [the dashboard](http://localhost:8095).

From the **StudyMap root**:

```powershell
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build spring-boot-admin-server
```

For an independent container, from this repository directory:

```powershell
docker build -t spring-boot-admin-server .
docker run --rm -p 8095:8095 spring-boot-admin-server
```

The Dockerfile builds with Maven/JDK 21 and skips tests. An independent container must also share connectivity with its clients for monitoring. No standalone Compose file is provided here.

## Client registration and network addresses

MeMap's Profile, Roadmap, AI, Notification, Payment, and Storage services contain Admin client settings. In the root Compose network, their registration URL is `http://spring-boot-admin-server:8095`.

The client requires the Admin client dependency (with an explicit compatible version if not managed by the client's dependency management):

```xml
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-client</artifactId>
    <version>3.4.4</version>
</dependency>
```

Example for a host-run Profile service:

```yaml
spring:
  boot:
    admin:
      client:
        url: http://localhost:8095
        instance:
          service-url: http://localhost:8082/profile
```

`client.url` must be reachable **from the client**. The advertised service/management URL must be reachable **from the Admin server**. A container's `localhost` refers to that container, not another service or the host.

For container-to-container monitoring, use URLs such as `http://profile-service:8082/profile`. StudyMap sets each backend's `SPRING_BOOT_ADMIN_URL` and service-specific advertised URL. When mixing host and container services, configure an address the monitoring server can actually reach.

The Admin server's own YAML does not import a `.env` file. Spring settings can be overridden through process environment, such as `SERVER_PORT`, or normal Spring configuration.

## Monitoring routes and checks

- `/` serves the Admin UI.
- `/instances` and `/applications` are framework-managed registration/listing resources.
- StudyMap's Compose health check requests `/actuator/health`. The Actuator starter is supplied transitively by the Admin server dependency; this repository does not add a custom endpoint exposure list. [Health](http://localhost:8095/actuator/health) and the dashboard check different aspects of availability.

For an empty/offline dashboard, check client registration logs, the registration URL, advertised service/management URLs, networking, and the client's exposed Actuator endpoints. Restarted registration behavior is not evidence of a persistent registry; no external registry store is configured here.

## Tests and source layout

```text
src/main/java/com/memap/adminserver/
├── SpringBootAdminServerApplication.java
└── config/SecurityConfig.java
src/main/resources/application.yml
Dockerfile
pom.xml
```

The repository currently has no test source files. `./mvnw.cmd test` runs Maven's test phase but does not demonstrate behavioral coverage when there are no tests. Do not infer client endpoint support from the features generally offered by Spring Boot Admin.

## StudyMap automation

[notify-studymap.yml](.github/workflows/notify-studymap.yml) sends `spring-boot-admin-server-main-updated` after pushes to `main` or manual dispatch when `STUDYMAP_DISPATCH_TOKEN` is configured. Missing credentials warn and skip sending.

StudyMap's published updater tracks this repository's `main` and updates its submodule pointer on StudyMap's default branch. It supports scheduled checks every 15 minutes and manual runs. [Spring Boot Admin main](https://github.com/MinhPham204/spring-boot-admin-server/tree/main) opens the branch directly.
