# Microservices AI Ticket Triage Platform

This repository contains a Java-based microservices solution for AI-assisted support ticket triage. The platform is designed to capture support requests, classify them using a large language model, and store the enriched ticket data for routing, prioritization, and downstream support operations.

## Executive Summary

Support teams often receive a high volume of requests with varying urgency, complexity, and ownership requirements. Manual triage is time-consuming, inconsistent, and slows response time. This project demonstrates how a lightweight microservice architecture can use AI to classify incoming tickets and improve operational efficiency.

This solution consists of two core services:

- Ticket Service: manages ticket lifecycle and persistence
- AI Classifier Service: classifies each ticket based on subject and description using an LLM

The architecture is intentionally simple and modular, making it suitable for learning, product demonstrations, and future extension into more production-grade systems.

## Business Value

The platform helps support organizations:

- reduce manual triage effort
- improve ticket routing accuracy
- prioritize urgent issues more effectively
- provide consistent classification outcomes
- shorten time-to-resolution for support requests

## Architecture Overview

```text
┌───────────────────────────────┐      REST / HTTP      ┌───────────────────────────────┐
│ Ticket Service                │ --------------------> │ AI Classifier Service        │
│ - Create / Read / Update /    │                       │ - Receive ticket metadata    │
│   Delete tickets              │                       │ - Classify intent / priority  │
│ - Persist ticket data         │                       │ - Recommend support team     │
│ - Call AI classifier          │                       │ - Return structured output   │
│ - Expose APIs for clients     │                       │ - /api/classify              │
└───────────────────────────────┘                       └───────────────────────────────┘
```

### Architectural Intent

The Ticket Service acts as the front-end and data layer, while the AI Classifier Service handles the intelligence layer. This separation allows the system to remain modular and easier to evolve independently.

The workflow is straightforward:

1. A client submits a support ticket.
2. The Ticket Service validates and stores the record.
3. The Ticket Service calls the AI Classifier Service with the ticket subject and description.
4. The classifier returns a structured result containing:
   - intent
   - sentiment
   - priority
   - suggestedTeam
5. The ticket is saved with the enriched metadata and is ready for support routing or review.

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
├── .idea/
└── .github/
```

## Services

### 1) AI Classifier Service

Location: `Project-1/ai-classifier-service`

This service exposes an API that accepts a ticket request and returns a classification result. It uses Spring AI together with a Groq-compatible OpenAI endpoint to perform the analysis.

Responsibilities:
- receive subject and description
- build classification prompt
- parse model response into a typed payload
- return structured triage metadata

Supported classification fields:
- `intent`
- `sentiment`
- `priority`
- `suggestedTeam`

Example output:

```json
{
  "intent": "ACCOUNT_ACCESS",
  "sentiment": "NEGATIVE",
  "priority": "HIGH",
  "suggestedTeam": "ACCOUNT_MANAGEMENT"
}
```

### 2) Ticket Service

Location: `Project-1/ticket-service`

This service is the API entry point for the ticket management workflow. It stores ticket records and calls the classifier before persisting the enriched result.

Responsibilities:
- create tickets
- fetch tickets by ID
- list paginated tickets
- update ticket status
- delete tickets
- call classifier service for enrichment
- persist classification metadata

## Technology Stack

### AI Classifier Service

- Java 17
- Spring Boot 3.4.1
- Spring AI
- Groq/OpenAI-compatible API integration
- Spring Validation
- Springdoc OpenAPI
- Actuator
- Resilience4j

### Ticket Service

- Java 17
- Spring Boot
- Spring Web
- Spring WebFlux / WebClient
- Spring Data JPA
- Hibernate
- H2 database (default local profile)
- PostgreSQL support
- Actuator

## Security and Production Readiness

This project is well-suited for learning and demonstration, but it is not yet a full enterprise-grade production deployment. Recommended follow-ups include:

- API authentication and authorization
- secret management via environment variables or a vault
- retry and timeout policies for AI service calls
- centralized logging and distributed tracing
- persistent production database configuration
- containerization with Docker
- orchestration using Kubernetes
- API gateway and rate limiting
- health checks and monitoring dashboards

## Prerequisites

Before running the solution, make sure you have:

- Java 17+
- Maven 3.9+
- A Groq API key or a compatible model endpoint
- Optional: PostgreSQL if you want to run a non-H2 setup

## Configuration

### AI Classifier Service

The service expects a Groq API key in the environment:

```bash
export GROQ_API_KEY=your_groq_api_key
```

The configuration file is:

- `Project-1/ai-classifier-service/src/main/resources/application.yaml`

Key configuration:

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

The Ticket Service uses the classifier service URL from configuration:

- `Project-1/ticket-service/src/main/resources/application.yml`

```yaml
server:
  port: 8080

app:
  classifier-service:
    base-url: ${CLASSIFIER_SERVICE_BASE_URL:http://localhost:8090}
```

## Quick Start

### Start AI Classifier Service

```bash
cd Project-1/ai-classifier-service
./mvnw spring-boot:run
```

### Start Ticket Service

```bash
cd Project-1/ticket-service
./mvnw spring-boot:run
```

## Interactive API Documentation

Both services expose interactive Swagger/OpenAPI documentation via Springdoc:

### AI Classifier Service Swagger UI

Once the classifier service is running on port `8090`:

```
http://localhost:8090/swagger-ui.html
```

**API Docs (JSON):**

```
http://localhost:8090/v3/api-docs
```

### Ticket Service Swagger UI

Once the ticket service is running on port `8080`:

```
http://localhost:8080/swagger-ui.html
```

**API Docs (JSON):**

```
http://localhost:8080/v3/api-docs
```

These UIs allow you to explore, test, and invoke all available endpoints directly from your browser.

## API Reference

### AI Classifier Service

#### POST `/api/classify`

Classifies a support ticket based on subject and description.

**Request:**

```bash
curl -X POST http://localhost:8090/api/classify \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Password reset issue",
    "description": "I updated my password but I still cannot access my account. The system rejects my credentials and I need help urgently."
  }'
```

**Request Body:**

```json
{
  "subject": "string",
  "description": "string"
}
```

**Response (200 OK):**

```json
{
  "intent": "ACCOUNT_ACCESS",
  "sentiment": "NEGATIVE",
  "priority": "HIGH",
  "suggestedTeam": "ACCOUNT_MANAGEMENT"
}
```

**Supported Values:**

| Field | Allowed Values |
|-------|---|
| intent | `BILLING`, `TECHNICAL_ISSUE`, `ACCOUNT_ACCESS`, `FEATURE_REQUEST`, `GENERAL_INQUIRY` |
| sentiment | `POSITIVE`, `NEUTRAL`, `NEGATIVE` |
| priority | `LOW`, `MEDIUM`, `HIGH`, `URGENT` |
| suggestedTeam | `BILLING_TEAM`, `TECHNICAL_SUPPORT`, `ACCOUNT_MANAGEMENT`, `PRODUCT_TEAM`, `GENERAL_SUPPORT` |

### Ticket Service

#### POST `/api/tickets`

Create a new ticket. The system automatically calls the classifier and enriches the ticket with classification metadata.

**Request:**

```bash
curl -X POST http://localhost:8080/api/tickets \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Cannot access my premium features",
    "description": "I was charged for the premium plan but my account still shows as free tier. Please help me regain access to my features.",
    "requesterEmail": "user@example.com"
  }'
```

**Request Body:**

```json
{
  "subject": "string",
  "description": "string",
  "requesterEmail": "string"
}
```

**Response (201 CREATED):**

```json
{
  "id": 1,
  "subject": "Cannot access my premium features",
  "description": "I was charged for the premium plan but my account still shows as free tier. Please help me regain access to my features.",
  "requesterEmail": "user@example.com",
  "status": "OPEN",
  "intent": "BILLING",
  "sentiment": "NEGATIVE",
  "priority": "HIGH",
  "suggestedTeam": "BILLING_TEAM"
}
```

#### GET `/api/tickets`

Retrieve paginated list of tickets.

**Request:**

```bash
curl -X GET "http://localhost:8080/api/tickets?page=0&size=20" \
  -H "Accept: application/json"
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| page | integer | Page number (0-indexed) |
| size | integer | Number of tickets per page (default: 20) |

**Response (200 OK):**

```json
{
  "content": [
    {
      "id": 1,
      "subject": "Cannot access my premium features",
      "description": "I was charged for the premium plan but my account still shows as free tier.",
      "requesterEmail": "user@example.com",
      "status": "OPEN",
      "intent": "BILLING",
      "sentiment": "NEGATIVE",
      "priority": "HIGH",
      "suggestedTeam": "BILLING_TEAM"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 20,
    "totalElements": 1,
    "totalPages": 1,
    "first": true,
    "last": true
  }
}
```

#### GET `/api/tickets/{id}`

Retrieve a single ticket by ID.

**Request:**

```bash
curl -X GET http://localhost:8080/api/tickets/1 \
  -H "Accept: application/json"
```

**Response (200 OK):**

```json
{
  "id": 1,
  "subject": "Cannot access my premium features",
  "description": "I was charged for the premium plan but my account still shows as free tier.",
  "requesterEmail": "user@example.com",
  "status": "OPEN",
  "intent": "BILLING",
  "sentiment": "NEGATIVE",
  "priority": "HIGH",
  "suggestedTeam": "BILLING_TEAM"
}
```

#### PATCH `/api/tickets/{id}/status`

Update the status of a ticket.

**Request:**

```bash
curl -X PATCH http://localhost:8080/api/tickets/1/status \
  -H "Content-Type: application/json" \
  -d '{
    "status": "RESOLVED"
  }'
```

**Request Body:**

```json
{
  "status": "string"
}
```

**Response (200 OK):**

```json
{
  "id": 1,
  "subject": "Cannot access my premium features",
  "description": "I was charged for the premium plan but my account still shows as free tier.",
  "requesterEmail": "user@example.com",
  "status": "RESOLVED",
  "intent": "BILLING",
  "sentiment": "NEGATIVE",
  "priority": "HIGH",
  "suggestedTeam": "BILLING_TEAM"
}
```

#### DELETE `/api/tickets/{id}`

Delete a ticket.

**Request:**

```bash
curl -X DELETE http://localhost:8080/api/tickets/1
```

**Response (204 NO CONTENT):**

Empty response body.

## Demo: Complete Workflow Example

Below is a complete example demonstrating the end-to-end workflow:

### Step 1: Start Services

```bash
# Terminal 1: Start classifier service
cd Project-1/ai-classifier-service
./mvnw spring-boot:run

# Terminal 2: Start ticket service
cd Project-1/ticket-service
./mvnw spring-boot:run
```

### Step 2: Create a Ticket

```bash
curl -X POST http://localhost:8080/api/tickets \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "API rate limit exceeded",
    "description": "My application is hitting the API rate limit after only a few requests. This is blocking my integration tests.",
    "requesterEmail": "dev@company.com"
  }'
```

**Expected Response:**

```json
{
  "id": 1,
  "subject": "API rate limit exceeded",
  "description": "My application is hitting the API rate limit after only a few requests. This is blocking my integration tests.",
  "requesterEmail": "dev@company.com",
  "status": "OPEN",
  "intent": "TECHNICAL_ISSUE",
  "sentiment": "NEGATIVE",
  "priority": "MEDIUM",
  "suggestedTeam": "TECHNICAL_SUPPORT"
}
```

### Step 3: Retrieve the Ticket

```bash
curl -X GET http://localhost:8080/api/tickets/1
```

### Step 4: Update Ticket Status

```bash
curl -X PATCH http://localhost:8080/api/tickets/1/status \
  -H "Content-Type: application/json" \
  -d '{
    "status": "IN_PROGRESS"
  }'
```

### Step 5: List All Tickets

```bash
curl -X GET "http://localhost:8080/api/tickets?page=0&size=10"
```

## Demo Screenshots

### Swagger UI - Ticket Service

The Ticket Service exposes interactive API documentation at `http://localhost:8080/swagger-ui.html`:

- All ticket endpoints are listed with clear descriptions
- Try-it-out functionality allows direct API testing
- Request/response schemas are displayed for reference
- Easy parameter input for pagination and filtering

### H2 Database Console

For local development, view the in-memory database at `http://localhost:8080/h2-console`:

```
JDBC URL: jdbc:h2:mem:ticketdb
Username: sa
Password: (empty)
```

This console allows you to:
- Browse ticket records
- Execute SQL queries
- inspect table schemas
- verify persisted classification metadata

### Swagger UI - Classifier Service

The AI Classifier Service exposes its documentation at `http://localhost:8090/swagger-ui.html`:

- POST `/api/classify` endpoint
- Direct testing of the LLM classification
- Real-time response inspection

## Database Configuration

The default local profile uses H2 in-memory storage.

H2 console:

```text
http://localhost:8080/h2-console
```

Default H2 settings:

```text
jdbc:h2:mem:ticketdb
username: sa
password: (empty)
```

PostgreSQL settings are included for non-development or staging profiles.

## Health Check and Metrics

Both services expose health and metrics endpoints via Spring Actuator:

### Classifier Service Health

```bash
curl http://localhost:8090/actuator/health
```

### Ticket Service Health

```bash
curl http://localhost:8080/actuator/health
```

### Metrics

```bash
curl http://localhost:8080/actuator/metrics
```

## Client-Facing Product Summary

This application is designed for support teams and service desk teams that need to automate the first layer of ticket handling. Instead of manually reviewing each ticket, the system uses AI to identify the nature of the problem and route it to the correct team.

### What the system does

- accepts incoming customer issues
- evaluates the request with AI
- determines issue type and urgency
- identifies likely customer sentiment
- recommends the suitable support team
- saves the result for operational workflows

### Benefits

- faster support triage
- improved consistency
- reduced manual workload
- better prioritization
- more transparent routing decisions

### Typical Use Cases

- SaaS support operations
- IT help desks
- internal service requests
- support workflow automation
- ticket routing for multi-team environments

## Enterprise Architecture Perspective

From an enterprise architecture standpoint, this repository demonstrates a service-oriented design in which:

- each service owns a clear domain boundary
- the Ticket Service handles operational data
- the AI Classifier Service owns the intelligent decision capability
- APIs define the communication contract between services
- configuration is environment-driven
- a simple modular design allows future evolution into containerized or cloud-native deployment

This is a practical reference pattern for combining traditional enterprise APIs with AI-driven decision-making.

## Roadmap and Future Enhancements

Recommended next steps:

- add authentication and authorization
- add Docker Compose for local orchestration
- implement resiliency patterns and request timeouts
- add structured logging and observability
- add CI/CD pipeline configuration
- add integration tests and API contract tests
- add event-driven processing with Kafka or RabbitMQ
- implement deployment manifests for Kubernetes or cloud environments
- expose richer analytics and support dashboards

## License

This repository does not currently declare a license in the project metadata. Before broader distribution, add an appropriate open-source license or confirm the licensing model for your organization.

## Conclusion

This project demonstrates a practical and extensible AI-powered ticket triage architecture. It combines modern Java microservice patterns with AI-assisted classification to streamline support operations and make the triage process faster, more consistent, and more scalable.

## Key Files

- `Project-1/ticket-service/src/main/java/in/coderkerdos/ticketservice/controller/TicketController.java`
- `Project-1/ticket-service/src/main/java/in/coderkerdos/ticketservice/service/TicketService.java`
- `Project-1/ticket-service/src/main/java/in/coderkerdos/ticketservice/client/ClassifierClient.java`
- `Project-1/ai-classifier-service/src/main/java/in/codekerdos/classifier/service/TicketClassifierService.java`
- `Project-1/ticket-service/src/main/resources/application.yml`
- `Project-1/ai-classifier-service/src/main/resources/application.yaml`

