# Smart Student

Student registration backend built with Java, Spring Boot and Maven, with Docker support.

## Tech stack

- Java 17
- Spring Boot (Spring Web MVC)
- Spring Data JPA
- MySQL
- Maven (wrapper included)
- Docker

## Project structure

- `src/main/java/com/manish/smartstudent/controller` — web controllers
- `src/main/java/com/manish/smartstudent/entity` — JPA entities
- `src/main/java/com/manish/smartstudent/repository` — Spring Data repositories
- `src/main/java/com/manish/smartstudent/CorsConfig.java` — CORS configuration
- `src/main/resources` — application configuration and static resources
- `Dockerfile` — container build for the application

## Prerequisites

- JDK 17
- A running MySQL database
- Docker (optional, for the container build)

## Configuration

Set your own local database connection in `src/main/resources/application.properties` using the `spring.datasource.url`, `spring.datasource.username` and `spring.datasource.password` properties. Use local credentials only and do not commit real passwords to the repository.

## Run locally

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run` instead.

## Build

```bash
./mvnw clean package
```

## Run with Docker

```bash
docker build -t smart-student .
docker run -p 8080:8080 smart-student
```

The container exposes port 8080. A reachable, configured MySQL database is still required.
