# Spring Boot RestTemplate Examples

A Java Spring Boot application demonstrating how to use `RestTemplate` to call external HTTP APIs. It also includes a few examples based on the HackerRank football-matches API problem.

## Features

- Simple REST endpoints
- External API proxying with Spring `RestTemplate`
- JSON response handling with Gson
- Football team goal and draw calculations
- Maven Wrapper support for portable builds

## Technology Stack

- Java 8
- Spring Boot 2.6.5
- Spring Web / `RestTemplate`
- Gson 2.9.0
- Maven

## Available Endpoints

| Method | Endpoint | Description | Parameters |
|---|---|---|---|
| `GET` | `/hello` | Returns `Hello` | None |
| `GET` | `/activity` | Returns a random activity from the Bored API | None |
| `GET` | `/projects` | Returns public API entries | None |
| `GET` | `/passengers` | Returns paginated passenger information | `pageNumber`, `pageSize` |
| `GET` | `/totalgoals` | Calculates the goals scored by a team in a year | `team`, `year` |
| `GET` | `/totaldraws` | Counts football matches that ended in a draw | `year` |

## Running the Application

### Prerequisites

- Java 8 or later
- Internet access to the external APIs
- No database or additional local services are required

### Using Maven Wrapper

**macOS/Linux:**

```bash
./mvnw spring-boot:run
```

**Windows:**

```cmd
mvnw.cmd spring-boot:run
```

Alternatively, run the main class `SpingtemplateApplication` from your IDE.

The application uses the default Spring Boot port:

```text
http://localhost:8080
```

## Example Requests

```bash
curl http://localhost:8080/hello
curl http://localhost:8080/activity
curl "http://localhost:8080/passengers?pageNumber=1&pageSize=10"
curl "http://localhost:8080/totalgoals?team=Barcelona&year=2011"
curl "http://localhost:8080/totaldraws?year=2011"
```

## Build and Test

```bash
./mvnw clean test
./mvnw clean package
```

The packaged application is created in `target/` and can be run with:

```bash
java -jar target/spingtemplate-0.0.1-SNAPSHOT.jar
```

## External APIs

- Bored API: `https://www.boredapi.com/api/activity`
- Public APIs: `https://api.publicapis.org/entries`
- Instant Web Tools: `https://api.instantwebtools.net/v1/passenger`
- HackerRank football matches API: `https://jsonmock.hackerrank.com/api/football_matches`

The responses and availability of these third-party services depend on the respective providers.
