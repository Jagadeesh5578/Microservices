# Microservices

AI-powered support ticket classification platform built with Java and Spring Boot. This repository contains a two-service microservice architecture where a ticketing service captures customer issues, calls an AI classifier service to determine intent, sentiment, priority, and the best team, and persists the enriched ticket data for further processing.

## Overview

The solution is designed as a lightweight reference implementation for ticket triage automation. It demonstrates how to combine:

- Spring Boot microservices
- REST APIs for service-to-service communication
- WebClient-based integration
- JPA persistence
- AI-assisted classification using Spring AI and Groq-compatible APIs

## Architecture

```text
┌──────────────────────┐      HTTP / REST      ┌────────────────────────────┐
│ Ticket Service       │ --------------------> │ AI Classifier Service      │
│ - Stores tickets     │                       │ - Classifies tickets      │
│ - Exposes REST API   │                       │ - Uses LLM via Spring AI  │
│ - Calls classifier   │                       │ - Returns structured data │
│ - H2/PostgreSQL      │                       │ - /api/classify           │
└──────────────────────┘                       └────────────────────────────┘
```

### Service Responsibilities

1. `ticket-service`
   - Manages ticket lifecycle operations
   - Creates and stores tickets
   - Calls the AI classifier for enrichment
   - Supports listing, fetching, updating status, and deleting tickets

2. `ai-classifier-service`
   - Accepts ticket subject and description
   - Uses a language model to classify the request
   - Returns normalized values for:
     - `intent`
     - `sentiment`
     - `priority`
     - `suggestedTeam`

## Repository Structure

```text
Microservices/
├── Project-1/
│   ├── ai-classifier-service/
│   │   ├── src/
│   │   ├── pom.xml
│   │   ├── mvnw
│   │   ├── mvnw.cmd
│   │   └── .mvn/
│   └── ticket-service/
│       ├── src/
│       ├── pom.xml
│       ├── mvnw
│       ├── mvnw.cmd
│       └── .mvn/
├── .gitignore
├── README.md
└── .idea/
```

## Tech Stack

### AI Classifier Service

- Java 17
- Spring Boot 3.4.1
- Spring AI
- Groq/OpenAI-compatible API
- Spring Validation
- Springdoc OpenAPI
- Resilience4j

### Ticket Service

- Java 17
- Spring Boot
- Spring Web
- Spring WebFlux / WebClient
- Spring Data JPA
- Hibernate
- H2 database (default)
- PostgreSQL support available
- Spring Actuator

## Prerequisites

Before running the services, ensure you have:

- Java 17 or later
- Maven 3.9+
- A Groq API key (or an OpenAI-compatible endpoint configured for the AI service)
- Optional: Docker or PostgreSQL if you want to run outside the default in-memory mode

## Configuration

### AI Classifier Service

The service reads the API key from the `GROQ_API_KEY` environment variable.

```bash
export GROQ_API_KEY=your_groq_api_key
```

Configuration is defined in:

- `Project-1/ai-classifier-service/src/main/resources/application.yaml`

Relevant settings:

```yaml
server:
  port: 8090

spring:
  ai:
    openai:
      api-key: ${GROQ_API_KEY}
      base-url: https://api.groq.com/openai
      chat:
        options:
          model: openai/gpt-oss-120b
```

### Ticket Service

The ticket service calls the classifier over HTTP and is configured using the classifier base URL.

Configuration is defined in:

- `Project-1/ticket-service/src/main/resources/application.yml`

Relevant settings:

```yaml
server:
  port: 8080

app:
  classifier-service:
    base-url: ${CLASSIFIER_SERVICE_BASE_URL:http://localhost:8090}
```

Default profiles:

- `h2` profile: local in-memory database
- `postgres` profile: PostgreSQL-backed deployment profile

## Quick Start

### 1. Start the AI Classifier Service

```bash
cd Project-1/ai-classifier-service
./mvnw spring-boot:run
```

The service starts on port `8090`.

### 2. Start the Ticket Service

```bash
cd Project-1/ticket-service
./mvnw spring-boot:run
```

The service starts on port `8080`.

## API Reference

### AI Classifier Service

#### POST `/api/classify`

Classifies a support ticket based on the provided subject and description.

Request body:

```json
{
  "subject": "Password reset issue",
  "description": "I changed my password but still cannot log in to the web portal. The app keeps returning an invalid credentials error."
}
```

Example response:

```json
{
  "intent": "ACCOUNT_ACCESS",
  "sentiment": "NEGATIVE",
  "priority": "HIGH",
  "suggestedTeam": "ACCOUNT_MANAGEMENT"
}
```

### Ticket Service

#### POST `/api/tickets`

Create a new ticket.

Request body:

```json
{
  "subject": "Password reset issue",
  "description": "I changed my password but still cannot log in to the web portal.",
  "requesterEmail": "user@example.com"
}
```

Example response:

```json
{
  "id": 1,
  "subject": "Password reset issue",
  "description": "I changed my password but still cannot log in to the web portal.",
  "requesterEmail": "user@example.com",
  "status": "OPEN",
  "intent": "ACCOUNT_ACCESS",
  "sentiment": "NEGATIVE",
  "priority": "HIGH",
  "suggestedTeam": "ACCOUNT_MANAGEMENT"
}
```

#### GET `/api/tickets`

Returns paginated tickets.

#### GET `/api/tickets/{id}`

Returns a single ticket by ID.

#### PATCH `/api/tickets/{id}/status`

Updates the status of a ticket.

#### DELETE `/api/tickets/{id}`

Deletes a ticket.

## Database

The ticket service defaults to the H2 in-memory database for local development.

H2 console:

```text
http://localhost:8080/h2-console
```

JDBC connection details:

```text
jdbc:h2:mem:ticketdb
username: sa
password: (empty)
```

PostgreSQL configuration is also included in the YAML file for non-local environments.

## Operational Notes

- The classifier service is a single dependency of the ticket service and is invoked synchronously via `WebClient`.
- The AI response is directly mapped into the ticket entity fields to support routing and prioritization.
- The system is best suited for demonstration, internal tooling, or learning scenarios before adding enterprise-grade resiliency patterns.

## Security and Production Readiness Considerations

This repository is a solid learning project, but it is not yet production-hardened. Recommended follow-ups include:

- Add authentication and authorization for public-facing APIs
- externalize secrets using Vault, AWS Secrets Manager, or Kubernetes Secrets
- configure retry, circuit breaking, and timeouts for downstream AI service calls
- add structured logging and tracing
- use a persistent database for production workloads
- add containerization and orchestration via Docker / Kubernetes
- add API gateway and rate limiting
- add integration tests and contract tests
- secure the Groq API key and enforce environment-based configuration

## License

This repository does not declare a license in the project metadata. If this project is intended for external use or distribution, add an appropriate license file and license header before publishing.

## Conclusion

This repository demonstrates a practical microservice pattern for AI-powered support ticket triage. It highlights how a traditional ticket system can be enhanced with LLM-based classification to reduce manual triage effort and speed up support workflows.

## Related Files

- `Project-1/ticket-service/src/main/java/.../controller/TicketController.java`
- `Project-1/ticket-service/src/main/java/.../service/TicketService.java`
- `Project-1/ticket-service/src/main/java/.../client/ClassifierClient.java`
- `Project-1/ai-classifier-service/src/main/java/.../service/TicketClassifierService.java`
- `Project-1/ai-classifier-service/src/main/resources/application.yaml`
- `Project-1/ticket-service/src/main/resources/application.yml`

