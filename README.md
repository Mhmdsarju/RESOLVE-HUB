<div align="center">

# ResolveHub

### Respond Faster. Resolve Smarter.

**Enterprise Incident Management, Real-Time Collaboration & AI-Powered Incident Response Platform**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio)
![Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)

[Overview](#overview) •
[Features](#core-features) •
[Architecture](#system-architecture) •
[AI Copilot](#ai-incident-copilot) •
[Installation](#local-development)

</div>

---

## Overview

ResolveHub is an enterprise-oriented, multi-tenant Incident Management and War Room Collaboration Platform designed to help engineering and operations teams detect, manage, investigate, and resolve critical incidents efficiently.

The platform brings monitoring integrations, automated incident creation, real-time communication, task management, AI-assisted incident analysis, and operational visibility into a unified workspace.

ResolveHub is built around modular architecture, event-driven workflows, secure multi-tenancy, and maintainable engineering practices.

### Key Objectives

- Reduce incident response and resolution time.
- Automate incident detection and alert routing.
- Enable real-time collaboration between engineering teams.
- Maintain centralized incident history and audit trails.
- Provide AI-assisted investigation and mitigation recommendations.
- Support secure multi-organization environments.
- Establish a foundation for scalable incident response infrastructure.

---

## Table of Contents

- [Core Features](#core-features)
- [System Architecture](#system-architecture)
- [Backend Architecture](#backend-architecture)
- [Incident Processing Flow](#incident-processing-flow)
- [Real-Time War Rooms](#real-time-war-rooms)
- [AI Incident Copilot](#ai-incident-copilot)
- [Event-Driven Architecture](#event-driven-architecture)
- [Data Architecture](#data-architecture)
- [Security and Multi-Tenancy](#security-and-multi-tenancy)
- [Frontend Architecture](#frontend-architecture)
- [Technology Stack](#technology-stack)
- [API Design](#api-design)
- [Project Structure](#project-structure)
- [Local Development](#local-development)
- [Testing and Observability](#testing-and-observability)
- [Reliability and Scalability](#reliability-and-scalability)
- [Deployment](#deployment)
- [Roadmap](#roadmap)

---

## Core Features

### Incident Management

- Manual and automated incident creation.
- Severity and priority-based incident classification.
- Incident lifecycle management.
- Team assignment and ownership tracking.
- Incident statistics and operational dashboards.
- Centralized incident timeline.
- Historical incident records.
- Incident-related investigation tasks.

### Monitoring and Alert Management

- Monitoring project creation and management.
- Prometheus integration.
- Grafana integration.
- Webhook-based alert ingestion.
- Configurable alert rules.
- Automated alert-to-incident conversion.
- Rule-based alert routing.
- Automatic investigation task creation.

### Real-Time War Room Collaboration

- Dedicated incident-specific war rooms.
- Real-time communication using Socket.IO.
- Participant management and presence.
- Persistent chat messages.
- Audio and video communication using WebRTC.
- Peer-to-peer media communication.
- Centralized collaboration during critical incidents.

### Task Management

- Manual and automated task creation.
- Task assignment to engineering teams.
- Task priority management.
- Task ownership and progress tracking.
- Incident-specific investigation workflows.

### Authentication and Authorization

- Email and password authentication.
- JWT-based authentication.
- Access and refresh token management.
- Refresh token rotation.
- OTP-based authentication workflows.
- Role-Based Access Control (RBAC).
- Secure HTTP-only cookies.
- Redis-backed authentication state.

### Organization and Team Management

- Multi-organization architecture.
- Organization onboarding and verification.
- Organization-level access control.
- Team creation and management.
- Member invitations.
- Team lead and engineer roles.
- Organization administration.
- Platform-level super administration.

### AI Incident Copilot

- AI-assisted incident analysis.
- Retrieval-Augmented Generation (RAG).
- Organization-specific knowledge base.
- Semantic knowledge retrieval.
- Document ingestion and embedding generation.
- Context-aware incident recommendations.
- Structured AI analysis.
- Persistent incident analysis history.

### Notifications

- Real-time notifications.
- Email notifications.
- Event-driven notification processing.
- Incident-related notifications.
- Task-related communication.

### Timeline and Audit

- Incident event tracking.
- User activity tracking.
- Centralized audit records.
- Incident history.
- Operational traceability.

### Subscription and Billing

- Subscription plan management.
- Razorpay payment integration.
- Organization subscription management.
- Payment history.
- Subscription scheduling.
- Platform-level billing administration.

### File Management

- Incident-related file uploads.
- Cloudinary storage integration.
- File management within incident workflows.

---

## System Architecture

ResolveHub follows a **Modular Monolithic Architecture** combined with **Clean Architecture** principles.

Business domains are organized into independent modules while sharing a common application runtime. Infrastructure dependencies are abstracted through interfaces and dependency injection.

This approach simplifies deployment and development while establishing clear boundaries for future service extraction.

### High-Level Architecture

```mermaid
flowchart TD

    Client[React Web Application]
    Monitoring[Prometheus / Grafana]
    Responders[Engineering Teams]

    Client -->|REST API| API[Express API]
    Responders --> Client
    Monitoring -->|Webhooks| API

    Client <-->|Socket.IO| Realtime[Real-Time Collaboration]
    Client <-->|WebRTC| Peers[Other Responders]

    API --> Middleware[Authentication / RBAC / Validation]
    Middleware --> Modules

    subgraph Modules[Domain Modules]
        Incident[Incident Management]
        Alert[Alert Management]
        Task[Task Management]
        Organization[Organization Management]
        Team[Team Management]
        WarRoom[War Room]
        AI[AI Copilot]
        Billing[Billing]
        Audit[Audit and Timeline]
    end

    Realtime --> WarRoom

    Modules --> PostgreSQL[(PostgreSQL)]
    Modules --> Redis[(Redis)]
    Modules --> Kafka[Apache Kafka]

    Kafka --> Consumers[Event Consumers]
    Consumers --> Email[Nodemailer]

    AI --> Vector[(pgvector)]
    AI --> Gemini[Google Gemini API]

    Modules --> Cloudinary[Cloudinary]
    Billing --> Razorpay[Razorpay]

    API --> Observability[OpenTelemetry / Prometheus]
```

### Architectural Principles

- Modular Monolith Architecture.
- Clean Architecture.
- SOLID Principles.
- Dependency Inversion.
- Separation of Concerns.
- Domain-Oriented Design.
- Repository Pattern.
- Dependency Injection.
- Event-Driven Architecture.
- Interface-Based Infrastructure Abstraction.

---

## Backend Architecture

The backend is built using Node.js, Express.js, and TypeScript.

Each business domain is organized into separate architectural layers to isolate business logic from frameworks, databases, and external services.

### Architectural Layers

| Layer | Responsibility |
| --- | --- |
| Domain | Business entities, rules, and contracts |
| Application | Use cases and application workflows |
| Infrastructure | Database repositories and external service implementations |
| Presentation | Controllers, routes, and request handling |
| Configuration | Dependency injection and infrastructure configuration |
| Shared | Common abstractions, utilities, constants, and errors |

### Request Lifecycle

```mermaid
flowchart LR

    Request[HTTP Request]
    Middleware[Middleware]
    Controller[Controller]
    UseCase[Application Use Case]
    Interface[Domain Interface]
    Repository[Repository Implementation]
    Database[(PostgreSQL)]

    Request --> Middleware
    Middleware --> Controller
    Controller --> UseCase
    UseCase --> Interface
    Interface --> Repository
    Repository --> Database
```

### Dependency Injection

ResolveHub uses **InversifyJS** for dependency injection.

Application use cases depend on abstractions rather than concrete infrastructure implementations.

Benefits include:

- Loose coupling between application components.
- Improved testability.
- Replaceable infrastructure implementations.
- Centralized dependency configuration.
- Maintainable business logic.
- Clear module boundaries.

---

## Incident Processing Flow

ResolveHub supports both manually created incidents and automated incidents generated from monitoring alerts.

Incoming alerts are processed according to their status, configured alert rules, and organization-specific routing rules.

### Automated Incident Workflow

```mermaid
sequenceDiagram

    participant M as Monitoring System
    participant A as Alert Processing
    participant R as Routing Rules
    participant I as Incident Module
    participant T as Task Module
    participant D as PostgreSQL

    M->>A: Send incoming alert
    A->>A: Validate automatic and firing status
    A->>R: Resolve routing rules
    R-->>A: Assigned team or no match
    A->>I: Create automated incident
    I->>D: Persist incident

    opt Assigned team has a lead
        A->>T: Create investigation task
        T->>D: Persist task
    end

    A->>D: Associate alert with incident
```

### Incident Classification

Severity and priority are maintained as separate domain concepts.

| Severity | Description |
| --- | --- |
| CRITICAL | Critical service impact |
| HIGH | Significant operational impact |
| MEDIUM | Moderate operational impact |
| LOW | Limited operational impact |

### Incident Priority

| Priority | Response Urgency |
| --- | --- |
| P1 | Highest priority |
| P2 | High priority |
| P3 | Medium priority |
| P4 | Low priority |

### Incident Lifecycle

```mermaid
stateDiagram-v2

    [*] --> OPEN
    OPEN --> IN_PROGRESS
    IN_PROGRESS --> RESOLVED
    RESOLVED --> CLOSED
    CLOSED --> [*]
```

The diagram represents the typical incident lifecycle. It does not imply that every alternative transition is prohibited by the current implementation.

---

## Real-Time War Rooms

War rooms provide a centralized collaboration environment where engineers can investigate incidents, exchange information, and coordinate resolution activities.

ResolveHub uses Socket.IO for real-time communication and WebRTC for audio and video collaboration.

### Real-Time Communication Architecture

```mermaid
sequenceDiagram

    participant A as Engineer A
    participant S as Socket.IO Server
    participant B as Engineer B

    A->>S: Join incident war room
    B->>S: Join incident war room

    A->>S: Send chat message
    S-->>B: Broadcast message

    A->>S: WebRTC signaling offer
    S-->>B: Forward offer

    B->>S: WebRTC signaling answer
    S-->>A: Forward answer

    A<<->>B: Peer-to-peer audio/video
```

### Communication Responsibilities

| Technology | Responsibility |
| --- | --- |
| Socket.IO | Messaging, room events, and signaling |
| WebRTC | Peer-to-peer audio and video communication |
| PostgreSQL | Persistent war room, participant, and message records |
| React | Collaboration interface and client-side interaction |

WebRTC media communication is separated from ordinary REST API communication.

TURN infrastructure and distributed Socket.IO coordination are recommended for larger production deployments.

---

## AI Incident Copilot

ResolveHub integrates an AI-powered incident copilot to assist engineers during incident investigation and resolution.

The copilot combines Large Language Models with Retrieval-Augmented Generation (RAG) to generate context-aware incident analysis using organization-specific knowledge.

### AI Capabilities

- Incident context analysis.
- Knowledge document ingestion.
- Text chunking and embedding generation.
- Semantic similarity search.
- Retrieval of relevant knowledge.
- Context-aware prompt construction.
- Structured incident analysis.
- AI-generated investigation recommendations.
- Persistent analysis records.

### RAG Architecture

```mermaid
flowchart TD

    subgraph Ingestion[Knowledge Ingestion Pipeline]

        Document[Knowledge Document]
        Chunking[Text Chunking]
        Embedding[Gemini Embedding Model]
        VectorDB[(PostgreSQL + pgvector)]

        Document --> Chunking
        Chunking --> Embedding
        Embedding --> VectorDB

    end

    subgraph Retrieval[Incident Analysis Pipeline]

        Incident[Incident Context]
        Search[Semantic Retrieval]
        Knowledge[Relevant Knowledge Chunks]
        Prompt[Context-Aware Prompt]
        Workflow[LangChain / LangGraph]
        LLM[Google Gemini]
        Analysis[Structured Incident Analysis]

        Incident --> Search
        VectorDB --> Search
        Search --> Knowledge
        Knowledge --> Prompt
        Incident --> Prompt
        Prompt --> Workflow
        Workflow --> LLM
        LLM --> Analysis

    end
```

### AI Technology Stack

| Technology | Purpose |
| --- | --- |
| Google Gemini | Language model and incident analysis |
| Gemini Embedding 2 | Semantic embedding generation |
| LangChain | LLM integration and retrieval workflows |
| LangGraph | AI workflow orchestration |
| pgvector | Vector storage and similarity search |
| PostgreSQL | Knowledge and analysis persistence |

### Embedding Configuration

- Embedding model: `gemini-embedding-2`
- Vector dimensions: `768`
- Vector storage: PostgreSQL with pgvector

### AI Application Use Cases

- `AnalyzeIncidentUseCase`
- `GetAIAnalysisUseCase`
- `IngestKnowledgeDocumentUseCase`
- `SearchKnowledgeUseCase`
- `GenerateRAGIncidentAnalysisUseCase`

### Knowledge Models

- `KnowledgeDocument`
- `KnowledgeChunk`
- `AIIncidentAnalysis`

AI-generated recommendations are intended to assist engineers rather than perform autonomous infrastructure remediation.

---

## Event-Driven Architecture

ResolveHub uses Apache Kafka to support asynchronous processing and reduce coupling between selected application workflows.

Event producers publish application events, while consumers handle asynchronous operations such as task-related processing and email delivery.

```mermaid
flowchart LR

    Modules[Application Modules]
    Producer[Kafka Producer]
    Kafka[Apache Kafka]

    Modules --> Producer
    Producer --> Kafka

    Kafka --> TaskConsumer[Task Event Handler]
    Kafka --> EmailConsumer[Email Event Handler]

    TaskConsumer --> Database[(PostgreSQL)]
    EmailConsumer --> Email[Nodemailer]
```

### Benefits

- Asynchronous event processing.
- Reduced coupling between application workflows.
- Separation of background operations from HTTP requests.
- Independent event handling.
- Foundation for distributed service extraction.
- Improved flexibility for future integrations.

### Future Event Reliability Improvements

- Transactional Outbox Pattern.
- Idempotent event consumers.
- Dead Letter Queues.
- Bounded retry mechanisms.
- Event replay tooling.
- Event schema versioning.
- Consumer lag monitoring.

These reliability improvements are planned architectural enhancements rather than guarantees of the current implementation.

---

## Data Architecture

ResolveHub uses PostgreSQL as its primary durable data store, Redis for temporary application state, and pgvector for AI knowledge retrieval.

### PostgreSQL

PostgreSQL stores relational application data, including:

- Users.
- Organizations.
- Teams and team members.
- Incidents.
- Tasks.
- Monitoring projects.
- Alert rules.
- Alert routing rules.
- Alerts.
- War rooms.
- Participants.
- Chat messages.
- Incident timelines.
- Audit logs.
- Notifications.
- Subscription plans.
- Subscriptions.
- Payment records.
- AI analysis.
- Knowledge documents.

### Redis

Redis supports temporary and authentication-related application state.

Responsibilities include:

- Refresh token storage.
- OTP-related temporary data.
- Authentication state.
- Rate limiting infrastructure.
- Temporary application storage.

### pgvector

pgvector extends PostgreSQL with vector storage and similarity search capabilities.

It is used for:

- Knowledge document embeddings.
- Semantic similarity search.
- Relevant knowledge retrieval.
- Retrieval-Augmented Generation.

### Cloudinary

Cloudinary provides cloud-based file storage for incident-related attachments.

### Data Storage Responsibilities

| Storage | Responsibility |
| --- | --- |
| PostgreSQL | Durable relational application data |
| Redis | Temporary authentication and application state |
| pgvector | Semantic knowledge retrieval |
| Apache Kafka | Asynchronous event transport |
| Cloudinary | File and attachment storage |

### ORM

ResolveHub uses Prisma ORM for database access, schema management, and database migrations.

---

## Security and Multi-Tenancy

ResolveHub is designed to support multiple organizations within a shared application environment.

Organization-level access controls restrict application workflows according to user identity, organization membership, and assigned roles.

### Role-Based Access Control

| Role | Responsibility |
| --- | --- |
| SUPER_ADMIN | Platform-level administration |
| ORG_ADMIN | Organization-level administration |
| ENGINEER | Incident response and engineering operations |

### Team Roles

| Role | Responsibility |
| --- | --- |
| LEAD | Team coordination and task ownership |
| MEMBER | Engineering and incident response activities |

### Security Mechanisms

- JWT access token authentication.
- Refresh token rotation.
- Secure HTTP-only cookies.
- Password hashing using bcrypt.
- OTP-based authentication workflows.
- Role-Based Access Control.
- Organization-level access middleware.
- Input validation using Zod.
- Helmet security middleware.
- CORS configuration.
- Redis-backed rate limiting infrastructure.
- Environment-based secret management.

### Authentication Architecture

```mermaid
flowchart TD

    User[User]
    Login[Authentication API]
    Validate[Validate Credentials]
    Database[(PostgreSQL)]
    Tokens[Generate Access and Refresh Tokens]
    Redis[(Redis)]
    Client[Authenticated Client]
    Protected[Protected API]
    RBAC[Role and Organization Access Control]

    User --> Login
    Login --> Validate
    Validate --> Database
    Validate --> Tokens
    Tokens --> Redis
    Tokens --> Client
    Client --> Protected
    Protected --> RBAC
```

Tenant isolation must be enforced at both authorization and data-access boundaries.

Cross-tenant access testing, webhook authentication reviews, and security regression tests remain important for production deployments.

---

## Frontend Architecture

The frontend is built using React, TypeScript, and Vite with a feature-oriented architecture.

Application features are separated into domain modules, while reusable components, hooks, utilities, and API configurations are maintained in shared layers.

### Frontend Engineering

| Concern | Technology |
| --- | --- |
| UI Framework | React |
| Language | TypeScript |
| Build Tool | Vite |
| Routing | React Router DOM |
| Client State | Zustand |
| Server State | TanStack Query |
| Forms | React Hook Form |
| Validation | Zod |
| HTTP Client | Axios |
| Styling | Tailwind CSS |
| Real-Time Events | Socket.IO Client |
| Audio and Video | WebRTC |
| Data Visualization | Recharts / ApexCharts |

### Frontend Design Principles

- Feature-oriented module organization.
- Reusable UI components.
- Separation of client and server state.
- Centralized API configuration.
- Protected routes.
- Role-based navigation.
- Query caching and invalidation.
- Real-time event handling.
- Type-safe application development.

---

## Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router DOM
- Zustand
- TanStack Query
- React Hook Form
- Zod
- Axios
- Socket.IO Client
- Recharts
- ApexCharts

### Backend

- Node.js
- Express.js
- TypeScript
- InversifyJS
- Prisma ORM
- Socket.IO
- Zod

### Database and Storage

- PostgreSQL
- Redis
- pgvector
- Cloudinary

### Messaging and Event Streaming

- Apache Kafka
- KafkaJS

### Artificial Intelligence

- Google Gemini API
- Gemini Embedding 2
- LangChain
- LangGraph
- Retrieval-Augmented Generation

### Real-Time Communication

- Socket.IO
- WebRTC

### External Integrations

- Razorpay
- Cloudinary
- Nodemailer
- Prometheus
- Grafana

### Testing and Observability

- Jest
- Vitest
- Testing Library
- Playwright tooling
- k6
- OpenTelemetry
- Prometheus

### Deployment

- AWS EC2
- Vercel
- Nginx
- PM2
- Linux

---

## API Design

ResolveHub exposes RESTful APIs organized around business domains.

### Incident APIs

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/incidents` | Create incident |
| GET | `/api/incidents` | Retrieve incidents |
| GET | `/api/incidents/stats` | Retrieve incident statistics |
| GET | `/api/incidents/:id` | Retrieve incident details |
| PATCH | `/api/incidents/:id/status` | Update incident status |
| PATCH | `/api/incidents/:id/assign` | Assign incident to team |

### AI Copilot APIs

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/ai/analyze` | Analyze incident |
| GET | `/api/ai/analysis/:incidentId` | Retrieve AI analysis |
| POST | `/api/ai/knowledge/ingest` | Ingest knowledge document |
| POST | `/api/ai/knowledge/search` | Search knowledge base |
| POST | `/api/ai/incidents/:incidentId/rag-analysis` | Generate RAG analysis |

### Additional API Modules

- `/api/auth`
- `/api/organizations`
- `/api/teams`
- `/api/tasks`
- `/api/monitoring-projects`
- `/api/alert-routing-rules`
- `/api/war-rooms`
- `/api/timeline`
- `/api/audit-logs`
- `/api/notifications`
- `/api/plans`
- `/api/subscriptions`
- `/api/payments`

---

## Project Structure

```text
RESOLVE-HUB/
│
├── backend/
│   ├── prisma/
│   ├── monitoring/
│   ├── k6-tests/
│   │
│   └── src/
│       ├── app/
│       ├── config/
│       ├── infrastructure/
│       ├── shared/
│       │
│       ├── modules/
│       │   ├── auth/
│       │   ├── organization/
│       │   ├── team-management/
│       │   ├── incident/
│       │   ├── task-management/
│       │   ├── monitoring/
│       │   ├── integration/
│       │   ├── alert/
│       │   ├── alertRule/
│       │   ├── alertRoutingRule/
│       │   ├── war-room/
│       │   ├── collaboration/
│       │   ├── timeline/
│       │   ├── audit-log/
│       │   ├── notification/
│       │   ├── file-management/
│       │   ├── ai-copilot/
│       │   ├── plan/
│       │   ├── subscription/
│       │   └── payment/
│       │
│       ├── instrumentation.ts
│       └── index.ts
│
├── frontend/
│   └── src/
│       ├── app/
│       ├── core/
│       ├── modules/
│       ├── pages/
│       ├── shared/
│       └── test/
│
└── README.md
```

---

## Local Development

### Prerequisites

Ensure the following services and tools are available:

- Node.js
- npm
- PostgreSQL
- pgvector extension
- Redis
- Apache Kafka
- Git
- Required external service credentials

### Clone Repository

```bash
git clone https://github.com/Mhmdsarju/RESOLVE-HUB.git

cd RESOLVE-HUB
```

### Backend Setup

```bash
cd backend

npm ci
```

### Environment Variables

Create a `.env` file inside the backend directory.

The following configuration is an illustrative local setup. Replace placeholder values and review configuration requirements before running the application.

```env
PORT=5555
NODE_ENV=development
FRONTEND_URL=http://localhost:5173

# PostgreSQL
DATABASE_URL=postgresql://postgres:password@localhost:5432/resolvehub

# Redis
REDIS_URL=redis://localhost:6379

# Kafka
KAFKA_BROKERS=localhost:9092
KAFKA_CLIENT_ID=resolvehub

# Authentication
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
JWT_RESET_SECRET=your_reset_secret

ACCESS_TOKEN_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d
RESET_TOKEN_EXPIRES_IN=15m

REFRESH_COOKIE_MAX_AGE=604800000
REFRESH_TOKEN_TTL=604800
RESET_TOKEN_TTL=900

# OTP
OTP_EXPIRES_IN=300
SIGNUP_EXPIRES_IN=600

# Email
EMAIL_USER=
EMAIL_PASSWORD=

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Artificial Intelligence
GEMINI_API_KEY=

# Payment
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
```

Never commit real credentials or production secrets to version control.

### Database Setup

```bash
npx prisma generate

npx prisma migrate deploy
```

### Start Backend

```bash
npm run dev
```

Default backend URL:

```text
http://localhost:5555
```

### Frontend Setup

Open another terminal.

```bash
cd frontend

npm ci
```

Create a frontend `.env` file.

```env
VITE_API_BASE_URL=http://localhost:5555/api
VITE_SOCKET_URL=http://localhost:5555
VITE_APP_NAME=ResolveHub
```

Start the frontend.

```bash
npm run dev
```

Default Vite development URL:

```text
http://localhost:5173
```

---

## Testing and Observability

ResolveHub includes testing and observability tooling to support application reliability and maintainability.

### Backend Testing

```bash
npm test

npm run test:coverage

npm run lint

npm run build
```

### Frontend Testing

```bash
npm run test:run

npm run test:coverage

npm run lint

npm run build
```

### Testing Strategy

- Unit testing.
- Application use-case testing.
- Component testing.
- Integration testing.
- API testing.
- Load testing.
- Authorization regression testing.

The repository includes Jest, Vitest, frontend testing tooling, and k6 load testing scripts.

### Observability

| Technology | Purpose |
| --- | --- |
| OpenTelemetry | Application instrumentation |
| Prometheus | Metrics collection |
| Grafana | Monitoring visualization |
| k6 | Load testing |

No throughput, latency, availability, or test coverage guarantees are claimed without measured results.

---

## Reliability and Scalability

ResolveHub is designed with clear domain boundaries and infrastructure abstractions to support future application growth.

The current modular monolith provides a practical foundation for maintaining business consistency without introducing unnecessary distributed system complexity.

### Current Architectural Foundation

- Modular business domains.
- Stateless-oriented REST API design.
- PostgreSQL-backed durable persistence.
- Redis-backed temporary state.
- Kafka-based asynchronous processing.
- Independent real-time communication workflows.
- Peer-to-peer WebRTC media communication.
- Dependency-injected infrastructure adapters.
- Feature-oriented frontend architecture.

### Scalability Strategy

| Engineering Challenge | Proposed Solution |
| --- | --- |
| Duplicate monitoring alerts | Idempotency keys and deduplication constraints |
| Concurrent incident updates | Optimistic locking and database transactions |
| Database and event consistency | Transactional Outbox Pattern |
| Failed event processing | Retry policies and Dead Letter Queues |
| Horizontal API scaling | Load balancing and multiple API instances |
| Distributed real-time communication | Redis-based Socket.IO adapter |
| Large incident histories | Cursor pagination and database indexing |
| Database query performance | Query plan analysis and tenant-aware indexes |
| Restrictive WebRTC networks | TURN relay infrastructure |
| AI knowledge isolation | Tenant-scoped vector retrieval |
| Operational recovery | Automated backups and recovery procedures |

### Future Distributed Architecture

As operational requirements grow, independently scalable domains can be extracted from the modular monolith.

Potential service boundaries include:

- Authentication Service.
- Incident Management Service.
- Alert Processing Service.
- Collaboration Service.
- Notification Service.
- AI Copilot Service.
- Billing Service.

Service extraction should be driven by actual operational requirements, workload characteristics, and scalability constraints rather than architectural complexity alone.

---

## Deployment

ResolveHub has been deployed using a cloud-based frontend and backend infrastructure.

### Deployment Architecture

```mermaid
flowchart TD

    User[End User]

    User --> Frontend[Vercel - React Frontend]
    User -->|HTTPS / WebSocket| Nginx[Nginx Reverse Proxy]

    subgraph AWS[AWS EC2]

        Nginx --> Backend[Node.js / Express]
        PM2[PM2 Process Manager] -.-> Backend

    end

    Backend --> PostgreSQL[(PostgreSQL + pgvector)]
    Backend --> Redis[(Redis)]
    Backend --> Kafka[Apache Kafka]

    Backend --> Gemini[Google Gemini]
    Backend --> Cloudinary[Cloudinary]
    Backend --> Razorpay[Razorpay]

    Backend --> Monitoring[Observability Infrastructure]
```

### Deployment Components

| Component | Infrastructure |
| --- | --- |
| Frontend | Vercel |
| Backend | AWS EC2 |
| Reverse Proxy | Nginx |
| Process Management | PM2 |
| Operating System | Linux |
| Primary Database | PostgreSQL |
| Temporary State | Redis |
| Event Streaming | Apache Kafka |

Current public deployment availability is not independently verified.

---

## Engineering Challenges

ResolveHub explores several real-world software engineering challenges:

- Multi-tenant application architecture.
- Secure authentication and authorization.
- Automated monitoring alert processing.
- Incident lifecycle management.
- Real-time bidirectional communication.
- WebRTC peer connection management.
- Asynchronous event-driven workflows.
- Modular application design.
- Database relationship management.
- AI knowledge retrieval and semantic search.
- External payment integration.
- Cloud deployment and infrastructure configuration.
- Application monitoring and observability.

---

## Roadmap

### Reliability

- [ ] Alert deduplication and idempotency.
- [ ] Transactional Outbox Pattern.
- [ ] Idempotent Kafka consumers.
- [ ] Dead Letter Queues.
- [ ] Advanced retry and recovery mechanisms.

### Incident Management

- [ ] Enhanced SLA tracking.
- [ ] Advanced escalation policies.
- [ ] On-call scheduling.
- [ ] Automated post-incident reports.
- [ ] Advanced incident analytics.

### Real-Time Collaboration

- [ ] Distributed Socket.IO scaling.
- [ ] Improved reconnection and recovery.
- [ ] TURN relay infrastructure.
- [ ] Advanced collaboration workflows.

### Artificial Intelligence

- [ ] Automated incident summarization.
- [ ] AI evaluation pipelines.
- [ ] Improved retrieval quality.
- [ ] Advanced knowledge isolation.
- [ ] Intelligent escalation recommendations.

### Infrastructure

- [ ] Expanded integration and concurrency testing.
- [ ] Automated backup and recovery.
- [ ] Container orchestration.
- [ ] Advanced CI/CD pipelines.
- [ ] Selective microservice extraction.

---

## Project Status

ResolveHub contains implementations of the core incident management, collaboration, authentication, monitoring, AI, and billing modules described in this documentation.

The project continues to evolve with a focus on reliability, scalability, security, and maintainability.

Proposed architectural improvements are documented separately from existing functionality.

---

## Author

**Mohammed Sarjun**

Software Developer | Full-Stack Engineering | System Design

[GitHub](https://github.com/Mhmdsarju)

---

## License

License confirmation is pending.

---

<div align="center">

### ResolveHub

**Respond Faster. Resolve Smarter.**

Built with a focus on reliable systems, scalable architecture, and intelligent incident response.

⭐ Star this repository if you find the project interesting.

</div>
