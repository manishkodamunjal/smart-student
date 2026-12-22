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

Database settings are read from environment variables. Set these in your shell, IDE run configuration, or deployment environment before starting the app:

- `DB_URL` — JDBC URL for your MySQL database (defaults to a local MySQL database if unset)
- `DB_USERNAME` — database username
- `DB_PASSWORD` — database password

See `.env.example` for the variable names. Never commit real credentials to the repository, and do not put a real password in `application.properties`.

Example (macOS/Linux):

```bash
export DB_URL="jdbc:mysql://localhost:3306/studentdb"
export DB_USERNAME="your-database-username"
export DB_PASSWORD="your-database-password"
```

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
docker run -p 8080:8080 -e DB_URL -e DB_USERNAME -e DB_PASSWORD smart-student
```

The container exposes port 8080. A reachable, configured MySQL database is still required.
