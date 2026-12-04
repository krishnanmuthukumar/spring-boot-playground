# Spring Redis Cache

A sample Spring Boot REST application demonstrating Redis caching for student records. It combines HTTP CRUD operations with JPA/PostgreSQL persistence and caches selected operations in Redis using a 60-second time-to-live (TTL).

---

## Tech Stack

* **Language:** Java 8
* **Framework:** Spring Boot 2.6.10
* **Libraries & Dependencies:**
  * Spring Web
  * Spring Data JPA
  * Spring Data Redis
  * PostgreSQL Driver
  * Lombok

---

## Project Structure

```text
├── pom.xml                                                 # Maven dependencies and build configuration
├── docker-redis.txt                                        # Redis Docker reference commands
└── src/
    ├── main/
    │   ├── java/org/krish/learn/
    │   │   ├── SpringRedisCacheApplication.java            # Spring Boot entry point
    │   │   ├── config/
    │   │   │   └── JPAConfig.java                          # Enables JPA repositories and caching
    │   │   ├── controller/
    │   │   │   └── StudentController.java                  # REST CRUD endpoints (/api/students)
    │   │   ├── service/
    │   │   │   └── StudentService.java                     # Cache-aware business logic
    │   │   ├── repository/
    │   │   │   └── StudentRepository.java                  # JpaRepository for Student entities
    │   │   └── entity/
    │   │       └── Student.java                            # JPA Student data model
    │   └── resources/
    │       └── application.properties                      # Database, Hibernate, and Redis configuration
    └── test/
        └── java/org/krish/learn/
            └── SpringRedisCacheApplicationTests.java       # Spring context-load tests
```

---

## Architecture & How It Fits Together

1. **API Layer (`StudentController`)**: Exposes REST endpoints under `/api/students` and delegates requests to the service layer.
2. **Service & Cache Layer (`StudentService`)**: Handles business logic and coordinates caching via Spring's cache annotations (`@Cacheable`, `@CachePut`, `@CacheEvict`). Cached entries in the `student` cache automatically expire after **60 seconds**.
3. **Persistence Layer (`StudentRepository`)**: Interacts with PostgreSQL to persist and retrieve `Student` records whenever a cache miss occurs or data is modified.

---

## Prerequisites & Configuration

Before running the application, ensure you have **Java 8**, **Maven**, **Docker** (for Redis), and **PostgreSQL** installed.

By default, the application expects the following local services (configured in `src/main/resources/application.properties`):
* **PostgreSQL:** `localhost:5432/postgres` (Username: `postgres`, Password: `postgres`)
* **Redis:** `localhost:6379`

> **Note:** Hibernate is configured with `ddl-auto=create`, meaning the database schema will be recreated automatically each time the application starts.

---

## Getting Started

### 1. Start Redis via Docker
```bash
docker run -d -p 6379:6379 --name myredis redis
```

### 2. Run the Application
Ensure your PostgreSQL instance is running, then start the Spring Boot app:
```bash
mvn spring-boot:run
```

### 3. Run Tests
Execute the test suite using Maven:
```bash
mvn test
```
