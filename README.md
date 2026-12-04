# Spring Batch Demo

A Spring Boot demo application that demonstrates a simple Spring Batch job triggered through a REST endpoint. The job reads fixed in-memory messages, converts them to uppercase, processes them in chunks, and prints them to the console.

## Features

- Spring Boot 2.7 application
- Spring Batch job configuration
- Custom `ItemReader`, `ItemProcessor`, and `ItemWriter`
- Chunk-oriented processing with a chunk size of 2
- REST endpoint for launching the batch job
- Unique job parameters generated with the current timestamp
- H2 in-memory database for Spring Batch metadata
- Job completion listener

## Technology Stack

- Java 11
- Spring Boot 2.7.1
- Spring Batch
- Spring Web
- Spring Data JPA
- H2 Database
- Maven
- JUnit 5

## How the Batch Job Works

1. `GET /startjob` invokes `JobInvocationController`.
2. The controller starts the `processJob` job with a timestamp-based parameter.
3. `step1` executes with a chunk size of 2.
4. `Reader` supplies six fixed in-memory messages.
5. `Processor` converts each message to uppercase.
6. `Writer` prints each processed item to the console.
7. `JobCompletionListener` prints a success message when the job completes.

## Prerequisites

- JDK 11 or later
- Maven 3.6+

## Getting Started

Clone the repository:

```bash
git clone https://github.com/krishnanmuthukumar/springbatch.git
cd springbatch
```

Run the application:

```bash
mvn spring-boot:run
```

The application starts on port `8080` by default.

## Trigger the Job

Open the endpoint in a browser or use `curl`:

```bash
curl http://localhost:8080/startjob
```

Response:

```text
Batch Job Invoked
```

Processed values and the completion status are printed to the application console.

## H2 Console

The H2 web console is enabled. With the application running, open:

```text
http://localhost:8080/h2-console
```

Use these connection settings:

```text
JDBC URL: jdbc:h2:mem:testdb
User Name: sa
Password: sa
```

## Configuration

Batch jobs are not started automatically at application startup:

```properties
spring.batch.job.enabled=false
```

The job must be launched through `GET /startjob` or another configured job launcher client.

## Project Structure

```text
src
├── main
│   ├── java/org/krish/learn/springbatch
│   │   ├── SpringbatchApplication.java
│   │   ├── config
│   │   │   └── BatchConfig.java
│   │   ├── controller
│   │   │   └── JobInvocationController.java
│   │   ├── listener
│   │   │   └── JobCompletionListener.java
│   │   └── steps
│   │       ├── Reader.java
│   │       ├── Processor.java
│   │       └── Writer.java
│   └── resources
│       └── application.properties
└── test
    └── java/org/krish/learn/springbatch
        └── SpringbatchApplicationTests.java
```

## Testing

Run the test suite with Maven:

```bash
mvn test
```

The existing test verifies that the Spring application context loads successfully.

## Notes

- The reader resets its count after returning `null`, allowing it to run again when invoked with a new execution.
- Each invocation uses `time` from `System.currentTimeMillis()` so the job parameters remain unique.
- The writer prints to standard output and does not persist processed messages.