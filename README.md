# studymap-monitor

Monitoring dashboard of [StudyMap](https://github.com/MinhPham204/studymap-platform), a learning platform built around visual roadmaps. It is a small [Spring Boot Admin](https://github.com/codecentric/spring-boot-admin) server that shows the health and runtime details of the Java services.

**Stack:** Java 21 · Spring Boot 3.5.4 · Spring Boot Admin 3.4.4

## What it shows

Six services register themselves here at startup: [profile](https://github.com/MinhPham204/studymap-profile), [roadmap](https://github.com/MinhPham204/studymap-roadmap), [AI](https://github.com/MinhPham204/studymap-ai), [notification](https://github.com/MinhPham204/studymap-notification), [payment](https://github.com/MinhPham204/studymap-payment) and [storage](https://github.com/MinhPham204/studymap-storage).

For each one the dashboard shows its health and whatever Actuator endpoints the service exposes, such as metrics. The gateway, the collaboration server and the frontends are not registered.

> The dashboard has no login. Use it on a local or private network only.

## Run

It needs no database or other service. With Java 21:

```bash
./mvnw spring-boot:run   # ./mvnw.cmd on Windows
```

Or with Docker:

```bash
docker build -t studymap-monitor .
docker run --rm -p 8095:8095 studymap-monitor
```

Open http://localhost:8095. In the [platform](https://github.com/MinhPham204/studymap-platform) stack it starts as the `spring-boot-admin-server` Compose service.

## Register a service

Add the client dependency:

```xml
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-client</artifactId>
    <version>3.4.4</version>
</dependency>
```

Then set both addresses:

```yaml
spring:
  boot:
    admin:
      client:
        url: http://localhost:8095                      # reachable from the service
        instance:
          service-url: http://localhost:8082/profile    # reachable from this server
```

Between containers, use Compose service names instead of `localhost`.

## Project structure

```text
src/main/java/com/memap/adminserver/
├── SpringBootAdminServerApplication.java
└── config/SecurityConfig.java
src/main/resources/application.yml   # Port 8095
```
