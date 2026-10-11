# Microservices

This repository contains a small Java/Spring Boot microservices project for an AI-powered support ticket workflow. It demonstrates how a ticketing service can enrich tickets using an LLM-based classifier before storing them in a database.

## Overview

The project is organized into two main services under `Project-1`:

- `ticket-service`: manages ticket records and exposes REST APIs for ticket creation, retrieval, status updates, and deletion.
- `ai-classifier-service`: receives a support ticket subject and description and returns a classification containing intent, sentiment, priority, and a recommended team.

Together, these services simulate a real-world ticket triage workflow where customer issues are classified before routing to the correct support team.

## Architecture

```text
+-------------------+        HTTP        +---------------------------+
| Ticket Service    | -----------------> | AI Classifier Service     |
| - CRUD tickets   |                    | - Groq / Spring AI LLM   |
| - WebClient call  |                    | - Ticket classification   |
| - H2/Postgres     |                    | - /api/classify          |
+-------------------+                    +---------------------------+
```

The `ticket-service` calls the classifier via `WebClient`, stores the result in the database, and exposes endpoints for ticket operations.

## Services

### 1) AI Classifier Service

Location: `Project-1/ai-classifier-service`

Responsibilities:
- Accepts a ticket payload with subject and description.
- Builds a classification prompt for the LLM.
- Returns a structured classification response:
  - `intent`
  - `sentiment`
  - `priority`
  - `suggestedTeam`

Tech stack:
- Java 17
- Spring Boot 3.4.1
- Spring AI
- Groq/OpenAI-compatible endpoint
- Springdoc OpenAPI

Ports:
- default: `8090`

### 2) Ticket Service

Location: `Project-1/ticket-service`

Responsibilities:
- Creates, lists, looks up, updates, and deletes tickets.
- Sends ticket content to the classifier service.
- Saves the response fields onto the ticket entity.
- Supports H2 in-memory storage by default.

Tech stack:
- Java 17
- Spring Boot 4.1.1 (project setup)
- Spring Data JPA
- Spring Web
- Spring WebFlux / WebClient
- H2 database
- PostgreSQL support available

Ports:
- default: `8080`
- H2 console: `http://localhost:8080/h2-console`

## Project Structure

```text
Microservices/
├── Project-1/
│   ├── ai-classifier-service/
│   │   ├── src/main/java/
│   │   ├── src/main/resources/
│   │   ├── pom.xml
│   │   └── mvnw
│   └── ticket-service/
│       ├── src/main/java/
│       ├── src/main/resources/
│       ├── pom.xml
│       └── mvnw
├── .gitignore
└── README.md
```

## Prerequisites

- Java 17+
- Maven or the included Maven wrapper (`./mvnw`)
- A Groq API key for the AI classifier

## Configuration

### AI Classifier Service

The classifier service reads the Groq API key from an environment variable:

```bash
export GROQ_API_KEY=your-groq-api-key
```

The service uses:
- `https://api.groq.com/openai`
- model: `openai/gpt-oss-120b`

### Ticket Service

The ticket service is configured with the classifier service base URL:

```yaml
app:
  classifier-service:
    base-url: ${CLASSIFIER_SERVICE_BASE_URL:http://localhost:8090}
```

You can override it with:

```bash
export CLASSIFIER_SERVICE_BASE_URL=http://localhost:8090
```

## Run the Services

### Start the AI classifier service

```bash
cd Project-1/ai-classifier-service
./mvnw spring-boot:run
```

### Start the ticket service

```bash
cd Project-1/ticket-service
./mvnw spring-boot:run
```

## API Endpoints

### AI Classifier Service

#### POST `/api/classify`

Request body example:

```json
{
  "subject": "Cannot login to my account",
  "description": "I reset my password, but the app still says my credentials are invalid."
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

Request body example:

```json
{
  "subject": "Cannot login to my account",
  "description": "I reset my password, but the app still says my credentials are invalid.",
  "requesterEmail": "user@example.com"
}
```

#### GET `/api/tickets`

Returns paginated tickets.

#### GET `/api/tickets/{id}`

Returns a ticket by ID.

#### PATCH `/api/tickets/{id}/status`

Updates the status of a ticket.

#### DELETE `/api/tickets/{id}`

Deletes a ticket.

## Example Workflow

1. Start both services.
2. Create a ticket using the ticket service.
3. The ticket service calls the AI classifier service.
4. The classifier identifies the ticket intent, priority, sentiment, and best team.
5. The ticket is saved with AI-generated metadata.

## Notes

- The default database for the ticket service is H2 and is intended for local development/testing.
- PostgreSQL is also configured in the application properties for alternate environments.
- This repository is a learning/demo project that demonstrates microservice integration and AI-assisted support operations.

## License

This project does not currently declare a repository license in the codebase, so it is best to confirm licensing before production use or redistribution.

## Future Improvements

- Add Docker Compose for running both services together.
- Add OpenAPI contract documentation for better API discoverability.
- Add security and authentication.
- Add Kafka or message-based eventing for asynchronous processing.
- Add a real database layer for staging/production deployment.

