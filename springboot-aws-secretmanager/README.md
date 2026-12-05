# Spring Boot AWS Secrets Manager

A Spring Boot 2 application that loads configuration values from AWS Secrets Manager and exposes them through a REST endpoint. The project uses the AWS Spring Cloud Secrets Manager integration and demonstrates both startup logging and `@Value` property injection.

## Features

- Imports a named AWS secret into the Spring environment
- Injects secret values with `@Value`
- Displays selected values at application startup
- Exposes loaded values through a REST endpoint
- Includes a basic Spring context test

## Technology Stack

- Java 8
- Spring Boot 2.4.3
- Spring Web
- AWS Spring Cloud Secrets Manager Config 2.3.0
- Maven

## Secret Configuration

The application imports:

```properties
spring.config.import=aws-secretsmanager:test/mysecret
```

This repository's `application.properties` currently contains a semicolon after the value. The standard property syntax without the trailing semicolon is shown above.

The secret `test/mysecret` is expected to contain properties such as:

```json
{
  "environment": "development",
  "dbname": "example_database",
  "username": "example_user",
  "password": "example_password",
  "mysecret": "example_value"
}
```

> The `/api/secrets` endpoint currently returns the password. Do not use this endpoint or return secrets as API responses in production. This README documents the existing behavior for learning purposes.

## AWS Setup

1. Create a secret in AWS Secrets Manager named `test/mysecret`.
2. Add the configuration properties shown above as the secret value.
3. Configure an AWS principal with permission to read the secret, such as `secretsmanager:GetSecretValue`.
4. Configure AWS credentials through an AWS profile, environment variables, IAM role, or another supported credential provider.

Example environment variable setup:

```bash
export AWS_REGION=us-east-1
export AWS_ACCESS_KEY_ID=your-access-key
export AWS_SECRET_ACCESS_KEY=your-secret-key
```

For EC2, ECS, or EKS deployments, prefer an attached IAM role over static credentials.

## Prerequisites

- Java 8 or later
- Maven, or the included Maven Wrapper
- Network access to AWS
- AWS credentials and permission to read `test/mysecret`
- The AWS secret available in the configured region

## Running the Application

### macOS/Linux

```bash
./mvnw spring-boot:run
```

### Windows

```cmd
mvnw.cmd spring-boot:run
```

Set the region and credentials as required by your environment, then start the application:

```bash
export AWS_REGION=us-east-1
./mvnw spring-boot:run
```

The application uses Spring Boot's default port:

```text
http://localhost:8080
```

## API Endpoint

### Get secret values

```http
GET /api/secrets
```

Example:

```bash
curl http://localhost:8080/api/secrets
```

Example response structure:

```json
{
  "environment": "development",
  "dbname": "example_database",
  "username": "example_user",
  "password": "example_password"
}
```

The values are supplied by AWS Secrets Manager and injected by Spring's environment/property mechanism.

## Startup Behavior

On startup, `SecretmanagerApplication` logs the `environment`, `username`, `password`, and `dbname` properties returned by the environment.

Check the application console after startup to see whether the AWS secret was loaded successfully.

## Build and Test

Run the tests:

```bash
./mvnw clean test
```

Build the application:

```bash
./mvnw clean package
```

Run the packaged JAR:

```bash
java -jar target/secretmanager-0.0.1-SNAPSHOT.jar
```

## Project Structure

```text
src/main/java/org/learning/springboot/aws/secretmanager/
├── SecretmanagerApplication.java  # Application entry point and startup logging
├── SecretManagerController.java   # REST endpoint for loaded properties
└── Config.java                    # Example component for a secret property

src/main/resources/application.properties
src/test/java/org/learning/springboot/aws/secretmanager/
└── SecretmanagerApplicationTests.java
```

## Security Considerations

- Never commit AWS access keys or secret values to source control.
- Avoid exposing passwords or credentials through controller responses.
- Grant only the AWS Secrets Manager permissions required by the application.
- Use short-lived credentials or IAM roles whenever possible.
- Consider masking or omitting secret fields in logs and monitoring output.
