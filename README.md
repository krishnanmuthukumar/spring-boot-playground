# Spring Boot Microservices

A multi-module sample of Java microservices built with Spring Boot and Spring Cloud Netflix. The repository demonstrates service discovery with Eureka, routing through Zuul, client-side load balancing, JWT authentication, and Hystrix fallbacks.

## Architecture

```text
Client
  |
  v
Zuul Gateway (8762)
  |---- /auth/**  ----> Auth Service (9100)
  |---- /gallery/** -> Gallery Service (8100)
  |---- /image/**  --> Image Service (8200)

All services register with Eureka Server (8761)
```

## Services

| Service | Port | Responsibility |
|---|---:|---|
| Eureka Server | `8761` | Service registration and discovery |
| Zuul Gateway | `8762` | External routing and JWT validation |
| Gallery Service | `8100` | Gallery endpoints and communication with Image Service |
| Image Service | `8200` | Provides image records |
| Auth Service | `9100` | Authenticates users and generates JWTs |

## Technology Stack

- Java 8
- Spring Boot 2.1.3
- Spring Cloud Greenwich SR1
- Netflix Eureka
- Netflix Zuul
- Netflix Hystrix
- Spring Security
- JJWT 0.9.0
- Maven

## Prerequisites

- Java 8 or a compatible JDK
- Maven, or each module's Maven Wrapper
- The five applications available from the repository
- Ports `8761`, `8762`, `8100`, `8200`, and `9100` available locally

## Running the System

Start the applications in this order:

### 1. Eureka Server

```bash
cd eureka-server
./mvnw spring-boot:run
```

Open the registry at:

```text
http://localhost:8761
```

### 2. Image Service

```bash
cd image-service
./mvnw spring-boot:run
```

### 3. Gallery Service

```bash
cd gallery-service
./mvnw spring-boot:run
```

### 4. Auth Service

```bash
cd auth-service
./mvnw spring-boot:run
```

### 5. Zuul Gateway

```bash
cd gateway-service
./mvnw spring-boot:run
```

On Windows, replace `./mvnw` with `mvnw.cmd`.

## Available Routes

Requests can pass through the gateway at `http://localhost:8762`.

| Route | Target | Description |
|---|---|---|
| `/gallery/` | Gallery Service | Displays the instance port for the gallery service |
| `/gallery/{id}` | Gallery Service | Creates a gallery and fetches image data |
| `/gallery/admin` | Gallery Service | Admin-area demonstration endpoint |
| `/image/images` | Image Service | Returns image records |
| `/auth/login` | Auth Service | Authentiation endpoint |

Direct service URLs are also available on the ports listed above.

## Authentication

The auth module uses Spring Security and JJWT. Login requests are sent to:

```http
POST /auth/login
Content-Type: application/json
```

Example body:

```json
{
  "username": "example",
  "password": "password"
}
```

After successful authentication, the auth service adds an `Authorization` response header containing a Bearer JWT.

Example use:

```bash
curl -i -X POST http://localhost:8762/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"example","password":"password"}'
```

Include the returned authorization value when accessing protected gateway routes:

```bash
curl -H 'Authorization: Bearer <token>' http://localhost:8762/gallery/1
```

The repository contains demonstration JWT configuration and should not use its sample secret or hard-coded credentials in production.

## Hystrix Fallback

The gallery service calls the image service through Eureka using a load-balanced `RestTemplate`. The `@HystrixCommand` on the gallery request provides a fallback that returns a gallery containing only the requested ID when the image lookup fails.

The current image controller deliberately throws an exception before returning its image list, so `/gallery/{id}` demonstrates the fallback behavior.

## Building the Project

Each module is an independent Maven project. Build a module with:

```bash
cd eureka-server
./mvnw clean package
```

Repeat the command in `auth-service`, `gateway-service`, `gallery-service`, and `image-service`.

To run all tests across the repository from a shell that supports loop commands:

```bash
for service in eureka-server auth-service gateway-service gallery-service image-service; do
  (cd "$service" && ./mvnw test) || exit 1
done
```

## Project Structure

```text
spring-boot-microservices/
├── eureka-server/       # Service discovery registry
├── gateway-service/     # Zuul gateway, security, and JWT validation
├── auth-service/        # Login and JWT issuance
├── gallery-service/     # Gallery API and Hystrix fallback
└── image-service/       # Image API
```

## Development Notes

- Each application has its own `pom.xml` and Maven Wrapper.
- Eureka and the gateway use legacy Spring Cloud/Netflix configuration properties.
- This repository is intended as a learning example rather than a production-ready platform.
- The gateway disables direct access to unconfigured Eureka service names and exposes selected routes instead.
