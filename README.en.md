# 🎓 EduConnect — Microservice-Based Education Platform

<div align="center">

[Türkçe](README.md) • **English**

[![Java 21](https://img.shields.io/badge/Java-21%20LTS-007396?logo=openjdk&logoColor=white)](#)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.10-6DB33F?logo=spring-boot&logoColor=white)](#)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2025.1.5-6DB33F)](#)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14-336791?logo=postgresql&logoColor=white)](#)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3-FF6600?logo=rabbitmq&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

**AI-Assisted, Local-LLM, Cloud-Native Microservice Architecture**

[🚀 Quick Start](#-quick-start) • [🏗️ Architecture](#️-system-architecture) • [📚 API Documentation](#-api-documentation) • [🤝 Contributing](#-contributing)

</div>

---

## 🗂️ Repository Layout

This repository holds all of EduConnect, including the web interface.

| Path | Contents |
|---|---|
| `backend/` | Backend: multi-module Maven project (`pom.xml`, `mvnw`, `Dockerfile`) |
| `backend/libs/` | Shared libraries (`common-*`) |
| `backend/platform/` | Infrastructure services: Config Server, Eureka, API Gateway |
| `backend/services/` | Business services: auth, user, course, assignment, event, club, notification, post, gamification, llm |
| [`frontend/`](frontend/README.md) | Web interface: React, TypeScript, Vite |
| `infra/` | Local environment files: Caddy, observability tools, database init, seed data, backup scripts |
| `docker-compose.yml`, `docker-bake.hcl` | Local stack and service image builds |
| `docs/` | API conventions |
| `.github/` | CI (backend and frontend), security scans, Dependabot |

Service configuration lives in a separate private repository: [`educonnect-config-repo`](https://github.com/berkecftc/educonnect-config-repo). The Config Server reads it with `CONFIG_GIT_USERNAME` and `CONFIG_GIT_TOKEN` (`.env.example`). It was not moved here because it contains secrets.

To build the web interface for serving:

```bash
cd frontend && npm ci && npm run build
```

Then set `FRONTEND_DIST=./frontend/dist` in `.env`; Caddy serves that folder.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Features](#-features)
3. [Technology Stack](#️-technology-stack)
4. [System Architecture](#️-system-architecture)
5. [Quick Start](#-quick-start)
6. [Config Server & Centralized Configuration](#️-config-server--centralized-configuration)
7. [Project Structure](#-project-structure)
8. [Microservices in Detail](#-microservices-in-detail)
9. [Inter-Service Communication](#-inter-service-communication)
10. [Database Design](#-database-design)
11. [Security Architecture](#-security-architecture)
12. [AI Integration](#-ai-integration)
13. [Development Guide](#-development-guide)
14. [Performance Optimization](#-performance-optimization)
15. [Troubleshooting](#-troubleshooting)
16. [API Documentation](#-api-documentation)
17. [Metrics & Monitoring](#-metrics--monitoring)

---

## 📌 Project Overview

**EduConnect** is a comprehensive education platform for universities and educational institutions, built on a **modern cloud-native architecture**.

### Core Goals
- ✅ **Scalability**: independent scaling through a microservice architecture
- ✅ **Privacy**: KVKK/GDPR compliance with a locally running LLM
- ✅ **Modularity**: new features are easy to add
- ✅ **Performance**: asynchronous messaging, caching, vector database
- ✅ **Gamification**: a points and badges system that motivates students
- ✅ **AI**: RAG-based club recommendations, content moderation, instructor copilot

### Project Statistics
- **Microservices**: 13
- **Java files**: 374
- **Lines of code**: 25,000+
- **REST endpoints**: 174
- **Feign clients**: 13
- **RabbitMQ exchanges**: 4
- **Database schemas**: 8

---

## 🌟 Features

### 🔐 Authentication & Authorization
- Stateless JWT authentication (JJWT 0.12.7)
- Multi-step account approval (student / academician / club official)
- Applications with supporting documents (files stored in MinIO)
- Access/refresh token flow
- Password management (change / forgot / reset)

### 📝 Course Management
- Academicians create and manage courses
- Two enrollment modes: direct enrollment and application-based (FCFS)
- Course materials and announcements
- File storage (MinIO)

### 📌 Assignments & Grading
- Assignment creation and submission management
- Grading by academicians
- File upload/download (MinIO integration)
- Course–assignment relationship validation

### 🎉 Event Management
- Club-based event organization
- Advisor academician approval and management
- **QR-code tickets**: unique QR codes generated with Google ZXing
- Capacity management and waiting list
- QR codes returned Base64-encoded

### 👥 Club Management
- Club profile and governance structure (president, board)
- Membership modes: direct join and approval-based
- Role change process (advisor approval)
- Club founding requests
- Logo management (MinIO)

### 📱 Social Module (Post Service)
- Blog-style content sharing
- Likes, comments, replies and bookmarks
- **Idempotent PUT/DELETE** like endpoints
- Asynchronous content moderation (LLM)
- Paginated listing (Spring Data Pageable)

### 🏆 Gamification
- 5 action types (POST_PUBLISHED, PROFILE_COMPLETED, DAILY_LOGIN, VALID_REPORT, ANSWER_ACCEPTED)
- Leaderboard
- Badges (3 kinds): First Step, Profile Complete, Fortnight Warrior
- Concurrency safety (JPA optimistic locking + 3 retries)
- Version-controlled schema with **10 Flyway migrations**

### 🤖 AI Service
- **Student Assistant**: Turkish intent detection
- **Instructor Copilot**: guidance in the context of a course
- **RAG Club Recommendations**: semantic search + LLM answer
- **Automatic Content Moderation**: comment classification (ZORBA = bullying | TEMIZ = clean)
- **Semantic Cache**: cache with a 0.90 cosine similarity threshold
- **Streaming Responses**: Server-Sent-Events-style token streaming

### 📧 Notifications
- Event-driven e-mail notifications
- Course announcements, assignment notices, account approval
- Event registration (ticket e-mail with QR code)
- Password reset link (single use)

---

## 🛠️ Technology Stack

### Backend Framework
| Technology | Version | Purpose |
|-----------|---------|------|
| **Java** | 21 LTS | Programming language |
| **Spring Boot** | 4.0.10 | Application framework |
| **Spring Cloud** | 2025.1.5 | Cloud-native components |
| **Spring Cloud Gateway** | Reactive (WebFlux + Netty) | API gateway |
| **Spring Cloud Netflix Eureka** | Built in | Service discovery |
| **Spring Cloud Config Server** | Built in | Centralized configuration |
| **Spring Data JPA** | Built in | ORM / persistence |
| **Spring Cache** | Built in | Caching abstraction |
| **Spring AMQP** | Built in | RabbitMQ integration |
| **Spring Security** | Built in | Authentication / authorization |
| **Spring AI** | 2.1.0 | LLM abstraction / RAG |

### Infrastructure & Libraries
| Technology | Version | Purpose |
|-----------|---------|------|
| **PostgreSQL** | 14 | Relational database |
| **Redis** | 6.2 (Stack) | In-memory cache, vector search |
| **RabbitMQ** | 3 | AMQP messaging |
| **MinIO** | server: community fork `pgsty/minio` (RELEASE.2026-08-04), client: minio-java 9.0.4 | S3-compatible object storage |
| **Ollama** | 0.34.3 | Local LLM runtime |
| **Mailpit** | 1.31.2 | Development SMTP server |
| **Docker Compose** | v2 | Containerized infrastructure |

### Specific Libraries
| Library | Version | Purpose |
|-----------|---------|------|
| **JJWT** | 0.12.7 | JWT creation / validation |
| **Spring Cloud OpenFeign** | Built in | Declarative HTTP client |
| **Resilience4j** | Built in | Circuit breaker, resilience |
| **Jackson** | 3 (managed by Boot) | JSON serialization |
| **Google ZXing** | 3.5.x | QR code generation |
| **Flyway** | 11 (managed by Boot) | Version-controlled schema migrations |
| **Apache Maven** | 3.x | Multi-module build tool |

---

## 🏗️ System Architecture

### Overview Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT (Frontend)                              │
└────────────────────────────────────────┬────────────────────────────────────┘
                                         │
                                         ▼
                    ┌────────────────────────────────────┐
                    │       API Gateway (8080)           │
                    │  • JWT validation                  │
                    │  • Header injection                │
                    │  • CORS & routing                  │
                    │  • Eureka service discovery        │
                    └────────────┬───────────────────────┘
                                 │
                ┌────────────────┼────────────────┐
                ▼                ▼                ▼
        ┌─────────────┐  ┌──────────────┐  ┌──────────────┐
        │ Config Srv  │  │ Eureka Srv   │  │   Services   │
        │ (8888)      │  │ (8761)       │  │   (8081-90)  │
        └─────────────┘  └──────────────┘  └──────────────┘


═══════════════════════════════════════════════════════════════════════════════

        BUSINESS SERVICES                              INFRASTRUCTURE:

        ┌────────────────┐
        │  Auth Service  │  ──────────────┐
        │  (identity)    │                │
        └────────────────┘                │

        ┌────────────────┐         ┌──────────────────┐
        │  User Service  │         │   PostgreSQL 14  │
        │  (profiles)    │         │   (8 schemas)    │
        └────────────────┘         └──────────────────┘

        ┌────────────────┐         ┌──────────────────┐
        │ Course Service │  ◄──────┤   Redis 6.2      │
        │  (courses)     │         │   (cache, ANN)   │
        └────────────────┘         └──────────────────┘

        ┌────────────────┐         ┌──────────────────┐
        │Assignment Srv  │  ◄──────┤   RabbitMQ 3     │
        │ (assignments)  │         │   (4 exchanges)  │
        └────────────────┘         └──────────────────┘

        ┌────────────────┐         ┌──────────────────┐
        │  Event Service │  ◄──────┤   MinIO          │
        │ (events / QR)  │         │ (object storage) │
        └────────────────┘         └──────────────────┘

        ┌────────────────┐         ┌──────────────────┐
        │  Club Service  │  ◄──────┤  Mailpit/SMTP    │
        │  (clubs)       │         │  (dev mail)      │
        └────────────────┘         └──────────────────┘

        ┌────────────────┐         ┌──────────────────┐
        │  Post Service  │  ◄──────┤   Ollama         │
        │  (social)      │         │  (local LLM)     │
        └────────────────┘         └──────────────────┘

        ┌────────────────┐
        │ Notification   │
        │  (e-mail)      │
        └────────────────┘

        ┌────────────────┐
        │Gamification Sv │
        │ (points/badges)│
        └────────────────┘

        ┌────────────────┐
        │  LLM Service   │
        │ (AI assistant) │
        └────────────────┘
```

### Service Discovery & Configuration Flow

```
Service startup:
  1. Download `application.yml` from the Config Server (port 8888)
  2. Register with the Eureka Server (port 8761)
     - Send the service name and port
  3. Learn the other services registered with Eureka
  4. When an HTTP request arrives, look up the target service in Eureka
  5. Make a synchronous call with a Feign client (load balanced)
  6. Listen for asynchronous messages from RabbitMQ
```

---

## 🚀 Quick Start

### Prerequisites

- **OS**: macOS / Linux / Windows (WSL2)
- **Docker**: Docker Engine + Docker Compose v2
- **Git**: version control
- **IDE**: IntelliJ IDEA Ultimate / VS Code + Extension Pack for Java
- **Java**: OpenJDK 21+ (the Maven Wrapper downloads Maven itself)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/berkecftc/EduConnect-Backend.git
cd EduConnect-Backend
```

Maven commands run from `backend/`; `docker compose` commands run from the repository root.

### 2️⃣ Start the Docker Infrastructure

```bash
cp .env.example .env   # fill in passwords and keys
docker compose up -d
```

To run all application services in Docker too, add `--profile app` (`--profile observability` for the monitoring stack, `--profile edge` for the TLS reverse proxy).

Containers started:
- ✅ **PostgreSQL** (port 5432)
- ✅ **Redis** (port 6379, admin UI: 8001)
- ✅ **RabbitMQ** (port 5672, admin UI: 15672)
- ✅ **MinIO** (port 9000, admin UI: 9001)
- ✅ **Mailpit** (port 1025 SMTP, UI: 8025)
- ✅ **Ollama** (port 11434)

Database, RabbitMQ, Redis and MinIO credentials come from `.env` (the keys in `.env.example`).

### 3️⃣ Download the Models (for the LLM)

During `docker compose up`, the `ollama-models` service downloads any missing models itself (`.env`: `OLLAMA_PULL_MODELS`, default `llama3.1:8b nomic-embed-text`). To download them by hand:

```bash
# Chat model
docker exec ollama ollama pull llama3.1:8b

# Embedding model (for RAG)
docker exec ollama ollama pull nomic-embed-text
```

### 4️⃣ Start the Spring Boot Applications

**Option A: From the IDE (IntelliJ IDEA)**

1. Open `backend/pom.xml` in IntelliJ as a project
2. `File → Project Structure → Project` → choose Java 21
3. Enable Maven auto-import
4. Right-click each service's `src/main/java/.../Application.java` class and choose `Run`

**Option B: From the terminal**

```bash
cd backend

# Build all modules
./mvnw clean install

# Config Server (required, start it first)
./mvnw -pl platform/config-server spring-boot:run &

# Eureka Server
./mvnw -pl platform/eureka-server spring-boot:run &

# API Gateway
./mvnw -pl platform/api-gateway spring-boot:run &

# Other services (can be started in parallel)
./mvnw -pl services/auth-services spring-boot:run &
./mvnw -pl services/user-service spring-boot:run &
# ... and so on
```

### 5️⃣ Check That It Works

```bash
# Check that the API Gateway is up
curl -X GET http://localhost:8080/api/clubs

# Eureka Dashboard
open http://localhost:8761

# RabbitMQ Management UI
open http://localhost:15672  # credentials from .env

# Redis Insight
open http://localhost:8001

# MinIO Console
open http://localhost:9001  # your_minio_user:your_minio_password

# Mailpit
open http://localhost:8025
```

### 6️⃣ Make a Test API Call

```bash
# Register
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test1234!",
    "firstName": "Test",
    "lastName": "User"
  }'

# Log in (get a token)
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test1234!"
  }' | jq '.accessToken' # get the token

# Protected endpoint (with the token)
curl -X GET http://localhost:8080/api/users/profile/[userId] \
  -H "Authorization: Bearer [YOUR_TOKEN]"
```

---

## ⚙️ Config Server & Centralized Configuration

### Overview

EduConnect manages every service's configuration **centrally** with **Spring Cloud Config Server**. Configuration files are pulled from an external **Git repository**, so:

- ✅ Code and configuration **stay separate**
- ✅ Each environment (dev/staging/prod) gets **its own configuration**
- ✅ Configuration changes **do not require rebuilding services**
- ✅ Internal secrets (database passwords, API keys) **live in that private repository**

### Config Server Architecture

```
┌─────────────────────────────────┐
│   Spring Cloud Config Server    │
│   (port 8888)                   │
└────────────────┬────────────────┘
                 │
                 │ clone-on-start: true
                 │
                 ▼
┌─────────────────────────────────────────────┐
│   Git Repository                            │
│ (https://github.com/berkecftc/...config..)  │
│                                             │
│  ├─ application.yml (global defaults)       │
│  ├─ application-dev.yml (development)       │
│  ├─ application-prod.yml (production)       │
│  ├─ auth-service.yml (service-specific)     │
│  ├─ course-service.yml                      │
│  └─ ... (other services' configs)           │
└────────────────┬────────────────────────────┘
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
[auth-svc] [user-svc] [course-svc] ...
```

### Config Server Configuration

**backend/platform/config-server/src/main/resources/application.yml**:

```yaml
server:
  port: 8888

spring:
  application:
    name: config-server
  cloud:
    config:
      server:
        git:
          uri: https://github.com/berkecftc/educonnect-config-repo.git
          # URL of the Git repository
          clone-on-start: true
          # The server clones the configs at startup
          search-paths: /
          # Look for config files in these folders

eureka:
  client:
    register-with-eureka: false
    # The Config Server does not register with Eureka (bootstrap phase)
    fetch-registry: false
```

### Client Configuration (Business Services)

Each service pulls its configuration from the Config Server **at startup**:

**backend/services/auth-services/src/main/resources/application.yml**:
```yaml
spring:
  config:
    import: "configserver:http://localhost:8888"
    # Import from the Config Server (port 8888)

  # The rest of the configuration comes from the Config Server
  application:
    name: auth-services

  jpa:
    hibernate:
      ddl-auto: update

server:
  port: 8081

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

### Config File Naming

Configuration files in the Git repository follow this convention:

```
application.yml                  # Global defaults (used by every service)
application-dev.yml             # Development profile
application-prod.yml            # Production profile

auth-services.yml               # Auth Service specific config
auth-services-dev.yml           # Auth Service + dev
auth-services-prod.yml          # Auth Service + prod

course-service.yml              # Course Service specific config
course-service-dev.yml
course-service-prod.yml

...and the same for the other services
```

### Request Flow with the Config Server

```
1. Auth Service starts:
   ├─ Reads application.yml: spring.profiles.active = ?
   ├─ spring.config.import: configserver:http://localhost:8888
   │
   └─ Request to the Config Server:
       → GET http://localhost:8888/auth-services/dev
       (service name: auth-services, profile: dev)

2. The Config Server responds:
   ├─ load application.yml (global)
   ├─ load application-dev.yml (profile specific)
   ├─ load auth-services.yml (service specific)
   └─ load auth-services-dev.yml (service + profile)

   (Later files override earlier ones)

3. The merged config → used by the Auth Service
```

### Profiles (Dev vs Prod)

**In development (local machine)**:
```bash
# Start the Auth Service with the 'dev' profile
java -Dspring.profiles.active=dev \
     -jar auth-services-1.0.0-SNAPSHOT.jar
```

Or in `application.yml`:
```yaml
spring:
  profiles:
    active: dev    # use the dev profile
```

**In production**:
```yaml
spring:
  profiles:
    active: prod   # use the production profile
```

### Typical Config File Layout

**Git repo: application-dev.yml** (example)
```yaml
# Database Configuration (Development)
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/educonnect
    username: eduadmin
    password: edu123

  jpa:
    database: postgresql
    generate-ddl: true

  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest

  redis:
    host: localhost
    port: 6379

  mail:
    host: localhost
    port: 1025           # Mailpit SMTP
    protocol: smtp

# MinIO Configuration
minio:
  url: http://localhost:9000
  access-key: minioadmin
  secret-key: minioadmin
  bucket-prefix: educonnect

# JWT Configuration
jwt:
  secret: dev-secret-key-only-for-testing    # ⚠️ Dev only!
  expiration: 3600000  # 1 hour

# Logging
logging:
  level:
    root: INFO
    com.educonnect: DEBUG

# Service URLs
service-urls:
  user-service: http://user-service:8082
  course-service: http://course-service:8083
```

**Git repo: application-prod.yml** (example)
```yaml
# Database Configuration (Production)
spring:
  datasource:
    url: jdbc:postgresql://prod-db.example.com:5432/educonnect_prod
    username: ${DB_USERNAME}          # read from an environment variable
    password: ${DB_PASSWORD}

  rabbitmq:
    host: ${RABBITMQ_HOST}
    port: 5672
    username: ${RABBITMQ_USER}
    password: ${RABBITMQ_PASSWORD}

  redis:
    host: ${REDIS_HOST}
    port: 6379
    password: ${REDIS_PASSWORD}

# JWT Configuration
jwt:
  secret: ${JWT_SECRET}               # read from an environment variable!
  expiration: 1800000  # 30 minutes

# Logging
logging:
  level:
    root: WARN
    com.educonnect: INFO
  file:
    name: /var/log/educonnect/app.log

# TLS/HTTPS
server:
  ssl:
    key-store: ${KEYSTORE_PATH}
    key-store-password: ${KEYSTORE_PASSWORD}
```

### Keeping Internal Secrets Safe

**Never do this**: plain-text passwords in the config repository
```yaml
# ❌ NEVER DO THIS!
spring:
  datasource:
    password: prod123456  # Dangerous!
```

**Do this instead**: use environment variables
```yaml
# ✅ The right way
spring:
  datasource:
    password: ${DB_PASSWORD}  # read from an environment variable
```

Then set the environment variables on the production server:
```bash
export DB_PASSWORD="real-password"
export RABBITMQ_USER="prod-user"
export JWT_SECRET="production-secret-key"
java -jar auth-services-1.0.0-SNAPSHOT.jar
```

Or in a Docker container:
```bash
docker run -e DB_PASSWORD="..." \
           -e RABBITMQ_USER="..." \
           -e JWT_SECRET="..." \
           auth-services-image
```

### Config Server Health Check

Check that the Config Server is running:

```bash
# Config Server status
curl http://localhost:8888/actuator/health

# Show one service's config
curl http://localhost:8888/auth-services/dev

# Example response:
{
  "name": "auth-services",
  "profiles": ["dev"],
  "label": "main",
  "version": "abc123...",
  "propertySources": [
    {
      "name": "https://github.com/berkecftc/.../application-dev.yml",
      "source": {
        "spring.datasource.url": "jdbc:postgresql://localhost:5432/...",
        ...
      }
    }
  ]
}
```

### Overriding Config in Local Development

Values from the Config Server can be **overridden with local environment variables**:

```bash
# Set the DB URL environment variable first
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/local-db"

# Start the service (the override value is used)
java -jar auth-services-1.0.0-SNAPSHOT.jar
```

Or from the IDE (IntelliJ IDEA):
1. **Run → Edit Configurations**
2. Go to **Environment variables**
3. Add: `SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/test-db`
4. Choose **Run**

### Resources

- 📖 [Spring Cloud Config Documentation](https://cloud.spring.io/spring-cloud-config/reference/html/)
- 🔐 [Config Server Security Best Practices](https://spring.io/projects/spring-cloud-config#security)
- 🚀 **Git Repository**: https://github.com/berkecftc/educonnect-config-repo

---

## 📂 Project Structure

```
EduConnect/
│
├── backend/                         # Multi-module Maven project
│   ├── pom.xml                      # Parent POM (20 modules)
│   ├── mvnw, .mvn/                  # Maven Wrapper
│   ├── Dockerfile                   # Shared image recipe for every service
│   ├── spotbugs-exclude.xml
│   │
│   ├── libs/                        # Shared libraries
│   │   ├── common-security/         # Identity headers, service token, audit log
│   │   ├── common-web/              # Problem error bodies, OpenAPI
│   │   ├── common-messaging/        # RabbitMQ, outbox, dead-letter queues
│   │   ├── common-storage/          # MinIO, upload validation
│   │   ├── common-resilience/       # Feign circuit breaker
│   │   ├── common-observability/    # Metrics and tracing settings
│   │   └── common-test/             # Testcontainers and test helpers
│   │
│   ├── platform/                    # Infrastructure services
│   │   ├── config-server/           # Centralized configuration (8888)
│   │   ├── eureka-server/           # Service registry (8761)
│   │   └── api-gateway/             # Reactive API gateway (8080)
│   │
│   └── services/                    # Business services
│       ├── auth-services/           # Authentication (8081)
│       ├── user-service/            # Profiles (8082)
│       ├── course-service/          # Courses (8083)
│       ├── assignment-service/      # Assignments (8084)
│       ├── event-service/           # Events, QR tickets (8085)
│       ├── club-service/            # Clubs (8086)
│       ├── post-service/            # Social feed (8087)
│       ├── notification-service/    # Notifications (8088)
│       ├── gamification-service/    # Points and badges (8089)
│       └── llm-service/             # AI assistant (8090)
│
├── frontend/                        # React + TypeScript + Vite interface
│
├── infra/                           # Local environment files
│   ├── caddy/                       # Reverse proxy and CSP
│   ├── observability/               # Prometheus, Alertmanager, Loki, Tempo, Alloy, Grafana
│   ├── postgres-init/               # One database per service
│   ├── dev-seed/                    # Development seed data
│   └── scripts/                     # Backup, restore and seed scripts
│
├── docs/
│   └── API-KONVANSIYONLARI.md       # API contract rules (Turkish)
│
├── .github/                         # CI, security scans, Dependabot
├── docker-compose.yml               # Local stack
├── docker-bake.hcl                  # Service image builds
├── .env.example
├── README.md                        # Turkish
└── README.en.md                     # English (this file)
```


---

## 📚 Microservices in Detail

### 1. Auth Service (Authentication)

**Responsibility**: all authentication and authorization

**Main endpoints**:
```
POST   /api/auth/register                              # Quick sign-up
POST   /api/auth/request/student-account              # Student application with documents
POST   /api/auth/request/academician-account          # Academician application
POST   /api/auth/login                                 # Log in (returns accessToken + refreshToken)
POST   /api/auth/refresh                               # Refresh the token
POST   /api/auth/logout                                # Log out
POST   /api/auth/change-password                       # Change password
POST   /api/auth/forgot-password                       # Password reset e-mail
POST   /api/auth/reset-password                        # Reset with a single-use link
GET    /api/auth/admin/requests/students              # Pending student applications (Admin)
POST   /api/auth/admin/approve-student/{id}           # Approve a student (Admin)
GET    /api/auth/admin/requests/academicians          # Academician applications (Admin)
POST   /api/auth/admin/approve-academician/{id}       # Approve an academician (Admin)
```

**Database tables** (`auth_db` schema):
- `users` - core user information
- `refresh_tokens` - issued refresh tokens
- `password_reset_tokens` - password reset tokens
- `student_requests` - pending student applications
- `academician_requests` - pending academician applications

**Roles**:
- `ROLE_STUDENT` - student
- `ROLE_ACADEMICIAN` - academician
- `ROLE_ADMIN` - system administrator
- `ROLE_CLUB_OFFICIAL` - club official
- `ROLE_PENDING_CLUB_OFFICIAL` - pending club official application

---

### 2. User Service (Profiles)

**Responsibility**: user profiles and API composition

**Main endpoints**:
```
GET    /api/users/profile/{userId}                    # Get a profile
PUT    /api/users/profile/{userId}                    # Update a profile (JSON/multipart)
POST   /api/users/me/profile-picture                  # Upload a profile picture
GET    /api/users/profile/{userId}/aggregated         # Combined profile (points + posts)
GET    /api/users/by-student-number/{no}              # Look up by student number
GET    /api/users/search/academicians?query=...       # Search academicians
DELETE /api/users/students/{userId}                   # Archive a student (Admin)
DELETE /api/users/academicians/{userId}               # Archive an academician (Admin)
```

**Notable pattern**: **API Composition**
- `GET /api/users/profile/{id}/aggregated` does the following:
  - GamificationClient → points, badges, rank
  - PostClient → recent posts
  - Merges the responses and returns them to the frontend

**MinIO integration**: profile pictures are stored in the `profile-pictures` bucket.

---

### 3. Course Service (Courses)

**Responsibility**: course creation, enrollment, announcements and materials

**Main endpoints**:
```
GET    /api/courses                                    # All courses
POST   /api/courses                                    # Create a course (multipart)
GET    /api/courses/{id}                               # Course details
DELETE /api/courses/{id}                               # Delete a course
POST   /api/courses/{id}/enroll-student                # Enroll a student (direct)
POST   /api/courses/{id}/apply                         # Apply to a course (FCFS)
GET    /api/courses/{id}/applications/pending         # Pending applications
PUT    /api/courses/applications/{id}/approve         # Approve an application
PUT    /api/courses/applications/{id}/reject          # Reject an application
POST   /api/courses/{id}/announcements                # Create an announcement
GET    /api/courses/{id}/enrolled-students            # Enrolled students (detailed)
GET    /api/courses/{id}/enrolled-students/ids        # Student ID list
```

**Enrollment modes**:
1. **Direct enrollment**: the academician supplies student IDs
2. **Application-based (FCFS)**: students apply, the academician approves or rejects

**RabbitMQ integration**:
- When an announcement is published → e-mail to enrolled students

**MinIO integration**: course cover images and materials live in the `course-covers` and `course-materials` buckets

---

### 4. Assignment Service (Assignments)

**Responsibility**: assignment creation, submissions, grading

**Main endpoints**:
```
POST   /api/assignments                                # Create an assignment (multipart)
GET    /api/assignments/course/{courseId}             # A course's assignments
POST   /api/assignments/{id}/submit                    # Submit an assignment (multipart)
PUT    /api/assignments/submissions/{id}/grade        # Grade a submission
GET    /api/assignments/course/{id}/submissions       # All submissions for a course
GET    /api/assignments/{id}/submissions              # All submissions for an assignment
GET    /api/assignments/my-assignments                # A student's assignments
GET    /api/assignments/files/download                # Download a file
```

**File handling**:
- Assignment files → `assignment-files` bucket
- Submission files → `submission-files` bucket

**Events it listens to**:
- When a course is deleted → delete all of its assignments and submissions

---

### 5. Event Service (Events)

**Responsibility**: event management, advisor approval, **QR-code tickets**

**Main endpoints**:
```
GET    /api/events                                     # Active events (public)
GET    /api/events/{id}                                # Event details
POST   /api/events                                     # Create an event (club official)
POST   /api/events/{id}/register                       # Register for an event (generates a QR code)
GET    /api/events/my-registrations                    # A student's registrations
GET    /api/events/advisor/pending                     # Events awaiting advisor approval
PUT    /api/events/{id}/advisor-approve                # Advisor approval
```

**QR-code tickets**:
```java
// When POST /api/events/{id}/register is called:
1. Create a registration UUID for the student
2. Turn the UUID into a QR code PNG with Google ZXing
3. Base64-encode it and add it to the response
4. The frontend can show the QR code on the phone
5. Scanning it at the event gate validates the registration
```

**Event states**:
- `PENDING_ADVISOR_APPROVAL` - waiting for advisor approval
- `APPROVED` - approved, open to the public
- `CANCELLED` - cancelled
- `PAST` - past event

---

### 6. Club Service (Clubs)

**Responsibility**: club profiles, membership, board structure

**Main endpoints**:
```
GET    /api/clubs                                      # All clubs (public)
GET    /api/clubs/{id}                                 # Club details
POST   /api/clubs/{id}/join                            # Join a club
DELETE /api/clubs/{id}/leave                           # Leave a club
POST   /api/clubs/{id}/logo                            # Upload a logo
GET    /api/clubs/my-memberships                       # My memberships
POST   /api/clubs/{id}/membership-request              # Membership request (approval-based)
GET    /api/clubs/internal/{id}/members/ids            # Member ID list (service token only)
GET    /api/clubs/internal/{id}/advisor-id             # Advisor ID (service token only)
GET    /api/clubs/search?name=...                      # Search by name
POST   /api/admin/clubs                                # Create a club (Admin)
DELETE /api/admin/clubs/{id}                           # Delete/archive a club (Admin)
```

**Membership modes**:
1. **Direct join**: the student joins and becomes a member immediately
2. **Approval-based**: the student applies and the club's officers must approve

**Board roles**:
- President
- Vice President
- Board Member
- Regular Member

**Role change process**:
- When the presidency changes, the club's advisor academician approves it
- Tracked in the `role_change_requests` table

---

### 7. Post Service (Social Feed)

**Responsibility**: blog-style content sharing and social interaction

**Main endpoints**:
```
POST   /api/posts                                      # Create a post
PUT    /api/posts/{id}                                 # Update a post
DELETE /api/posts/{id}                                 # Delete a post
GET    /api/posts                                      # Published posts (paginated)
GET    /api/posts/{id}                                 # Post details
GET    /api/posts/saved                                # Saved posts
PUT    /api/posts/{id}/likes                           # Like (idempotent)
DELETE /api/posts/{id}/likes                           # Remove a like
POST   /api/posts/{id}/comments                        # Add a comment
GET    /api/posts/{id}/comments                        # List comments
DELETE /api/posts/{id}/comments/{cid}                  # Delete a comment
POST   /api/posts/{id}/bookmarks                       # Save
```

**Idempotent like pattern**:
```
PUT /api/posts/{id}/likes    → Already liked? Yes: no change, No: add
DELETE /api/posts/{id}/likes → Already liked? Yes: remove, No: no error
POST /api/posts/{id}/likes   → Toggle (like / unlike)
```

**Asynchronous content moderation**:
- A comment is posted → a `post.comment.moderate` event is published to RabbitMQ
- LLM Service → analyzes the comment → clean (TEMIZ) or bullying (ZORBA)?
- Post Service → receives the result and updates the comment's visibility

**Pagination**:
- Paginated listing with Spring Data `Pageable`
- Default: 10 items, newest first by publish date

---

### 8. Notification Service (Notifications)

**Responsibility**: event-driven e-mail notifications

**Events it listens to**:
```
user.account.status              → account approved/rejected notice
user.password.reset              → password reset link
event.created                    → event announcement to club members
event.registered                 → event ticket e-mail to the student (with QR code)
course.announcement.created      → course announcement notice
course.assignment.created        → assignment notice
```

**Property**: stateless service
- Keeps no database
- Only listens to RabbitMQ messages
- Sends e-mail with Spring JavaMailSender

**Mailpit integration** (development):
- SMTP: `localhost:1025`
- Web UI: `http://localhost:8025`
- Sent e-mails show up there

---

### 9. Gamification Service

**Responsibility**: points, badges, leaderboard

**Main endpoints**:
```
GET    /api/gamification/internal/users/{id}/summary  # A user's points summary
GET    /api/gamification/leaderboard?limit=20         # Leaderboard (top 20)
```

**Points**:
| Action | Points | Note |
|-------|------|-----|
| POST_PUBLISHED | 10 | Publishing a post |
| PROFILE_COMPLETED | 100 | Completing the profile (once) |
| DAILY_LOGIN | Varies | Daily login (7-day streak = +50 bonus) |
| VALID_REPORT | 15 | A valid report |
| ANSWER_ACCEPTED | 50 | An accepted answer |

**Daily limit**: each action type earns points at most 3 times a day

**Badges** (3):
```
First Step (formerly First Blood) → first post shared
Profile Complete                  → all required profile fields filled in
Fortnight Warrior                 → DAILY_LOGIN 14 days in a row
```

**Badge images**: served as inline SVG (no CDN dependency)

**Concurrency safety**:
- Optimistic locking with the `@Version` annotation
- Concurrent update conflict → `ObjectOptimisticLockingFailureException`
- Catch → retry 3 times (exponential backoff)
- If it still fails, route the message to the DLQ (dead letter queue)

**Leaderboard**:
- Top 20 (configurable, max 100)
- Enriched with names from the User Service
- Optimized with caching

**Flyway migrations** (10):
```
V1__init_gamification_schema.sql
V2__migrate_to_gamification_db_schema.sql
V3__add_daily_limit_lookup_index.sql
V4__add_leaderboard_sort_index.sql
V5__create_user_badges_table.sql
V6__rename_first_blood_badge.sql
V7__backfill_user_badges.sql
V8__backfill_first_step_badge.sql
V9__add_and_backfill_fortnight_warrior_badge.sql
V10__backfill_profile_complete_badge.sql
```

---

### 10. LLM Service (AI)

**Responsibility**: LLM-based assistants, RAG, content moderation

**Main endpoints**:
```
POST   /api/ai/student-assistant                      # A student's question
POST   /api/ai/instructor-copilot                     # Help for academicians
POST   /api/ai/agent                                  # Unified agent (streaming)
```

#### **Component 1: Student Assistant**

```
Student → "Can you recommend clubs for someone interested in AI?"
         ↓
Service → Turkish intent detection
         ↓
        Does the message mention "club" (kulüp)? → Yes
         ↓
ClubRecommendationService → RAG
         ↓
SimpleVectorStore.similaritySearch(query, topK=5)
         ↓
Turkish stopword removal (~100 words) + regex
         ↓
LLM → "Computer Society, Technology Club..."
```

#### **Component 2: Instructor Copilot**

```
Academician → "/api/ai/instructor-copilot"
             → {"question": "Which topic should I teach this week?"}
              ↓
Service → CourseServiceClient
         (fetch the academician's courses)
         ↓
         → AssignmentServiceClient
         (fetch pending assignments)
         ↓
         → System prompt:
            "You are a Turkish-speaking teaching assistant.
             Course: [course name], [lecture note summaries]
             Pending assignments: [list]
             Which topic should I teach?"
         ↓
LLM → answer in Turkish
```

#### **Component 3: Unified Agent (Streaming)**

```
POST /api/ai/agent
Content-Type: application/json; charset=utf-8
{
  "message": "How do I find clubs?",
  "userId": "...",
  "streaming": true
}

Response: text/event-stream
─────────────────────────────
Control flow:

1. SemanticCacheService.searchCache(message)
   ↓
2. Similarity > 0.90 ?
   ├─ YES: split the cached answer into words
   │       Flux.fromIterable().delayElements(50ms) → simulated typing
   │
   └─ NO: send it to the LLM
            ↓
            ChatClient.prompt().stream().content()
            ↓
            Send each token to the frontend (SSE)
            ↓
            Accumulate in a StringBuffer
            ↓
            onComplete() → write to the cache (Redis)
```

**Semantic cache properties**:
- Vector store: Redis (RediSearch + HNSW)
- Similarity threshold: 0.90 cosine similarity
- Stored metadata: `{type: "semantic_cache", cachedResponse: "..."}`
- Benefit: asking the same question again does not call the LLM

#### **Component 4: RAG Club Recommendations**

```
Process:
  1. At startup, ClubIngestionService runs via @PostConstruct
  2. Fetch all clubs from the Club Service (JdbcTemplate)
  3. Build a Turkish text for each club:

     ┌──────────────────────────────────┐
     │ Club name: Computer Society      │
     │ Category: Technology             │
     │ Description: AI, software...     │
     │ Meeting day: Wednesday 18:00     │
     └──────────────────────────────────┘

  4. Turn it into a 768-d vector with nomic-embed-text
  5. Add it with SimpleVectorStore.add(Document)
  6. Save to data/vector-store.json

┌─────────────────────────────────┐
│ At query time:                  │
├─────────────────────────────────┤
│ 1. Student: "Interested in AI…" │
│ 2. Vector store → topK=5        │
│    similarity search            │
│ 3. Turkish stopword removal     │
│ 4. Add club names via regex     │
│ 5. Deduplicate (LinkedHashSet)  │
│ 6. LLM prompt:                  │
│    "Recommend these: [list]"    │
│ 7. Natural Turkish answer       │
└─────────────────────────────────┘
```

#### **Component 5: Automatic Content Moderation**

```
From the Post Service:
  POST /api/posts/{id}/comments
                ↓
  Comment posted → RabbitMQ
                 ↓
  moderation.exchange [post.comment.moderate]
                ↓
  LLM Service → AiModerationService.classify(text)
                ↓
                { temperature: 0 (deterministic),
                  system: "Turkish content classification",
                  prompt: "Is the comment acceptable? TEMIZ | ZORBA",
                  max_tokens: 10 }
                ↓
  LLM → "TEMIZ" (or "ZORBA")
                ↓
  ModerationDecisionParser (parses the output)
                ↓
  RabbitMQ → back to the Post Service
                ↓
  The comment is marked hidden/approved
```

---

## 📡 Inter-Service Communication

### Synchronous Communication (OpenFeign)

```java
// Example: User Service → Gamification Service
@FeignClient(name = "gamification-service")
public interface GamificationClient {
    @GetMapping("/api/gamification/internal/users/{id}/summary")
    GamificationSummaryDto getSummary(@PathVariable("id") UUID userId);
}

// Usage:
@Service
public class ProfileAggregationService {
    @Autowired
    private GamificationClient gamificationClient;

    public AggregatedProfileDto aggregate(UUID userId) {
        GamificationSummaryDto gamif = gamificationClient.getSummary(userId);
        // ... other Feign calls
        return combined;
    }
}
```

**Feign configuration**:
- Timeout: 500 ms (connectTimeout + readTimeout)
- Load balancing: through Eureka (round-robin)
- Circuit breaker: Resilience4j

### Service Identity (Internal Endpoints)

Service-to-service endpoints live under `/api/<service>/internal/**`. The gateway answers these paths with 404 from the outside; the services accept only a service token that carries `ROLE_SERVICE`.

- The calling service gets a short-lived token from auth-service with **client credentials**: `POST /api/auth/internal/token` (HTTP Basic `client_id:client_secret`, `grant_type=client_credentials`).
- The token is signed with RS256; `aud` = `educonnect-internal`, `token_use` = `service`, `sub` = client name. The gateway does not accept this audience, so a service token cannot be used from outside.
- A service token is valid only on internal paths; on other endpoints it is treated like an anonymous request.
- `common-security` caches the token and renews it before it expires. Feign clients add it with `configuration = ServiceTokenFeignConfiguration.class`, RestTemplates with `ServiceTokenHttpRequestInterceptor`.
- Client secrets are stored in the config repo with `{cipher}`: `educonnect.security.service-client.secret` in the calling service, `educonnect.security.service-clients.<client>` (bcrypt hash) in auth-service.

| Caller | Internal endpoint |
|---|---|
| notification-service | `POST /api/auth/internal/users/emails`, `GET /api/clubs/internal/{id}/members/ids` |
| event-service | `GET /api/clubs/internal/{id}/advisor-id`, `/by-advisor/{id}/ids`, `/{id}/is-member/{studentId}` |
| user-service | `GET /api/gamification/internal/users/{id}/summary`, `GET /api/posts/internal/users/{id}/recent` |
| llm-service | `PUT /api/posts/internal/{postId}/moderation` |

### Asynchronous Communication (RabbitMQ)

```yaml
# Exchanges & queues

user-exchange (Direct):
  ├─ user.account.status → notification-event-created-queue
  └─ user.password.reset → password-reset-queue

course.exchange (Topic):
  ├─ course.announcement.created → notification-course-announcement-queue
  └─ course.assignment.created → notification-course-assignment-queue

club-exchange (Direct):
  ├─ event.created → notification-event-created-queue
  └─ event.registered → notification-registration-queue

gamification.exchange (Topic):
  └─ gamification.*.* → gamification.points.queue
```

**Publisher example** (Post Service):
```java
@Service
@RequiredArgsConstructor
public class PostService {
    private final RabbitTemplate rabbitTemplate;

    public void publishPost(Post post) {
        rabbitTemplate.convertAndSend(
            "gamification.exchange",
            "gamification.user.post_published",
            new GamificationEvent(post.getAuthorId(), ActionType.POST_PUBLISHED)
        );
    }
}
```

**Listener example** (Gamification Service):
```java
@Service
@RequiredArgsConstructor
public class GamificationEventListener {

    @RabbitListener(queues = "gamification.points.queue")
    public void handleGamificationEvent(GamificationEvent event) {
        userReputation.addPoints(event.getUserId(), event.getActionType().getPoints());
    }
}
```

---

## 💾 Database Design

### Schema Layout (Schema per Service)

```sql
-- PostgreSQL database: educonnect
-- 8 logical schemas:

CREATE SCHEMA auth_db;        -- Auth Service
CREATE SCHEMA user_db;        -- User Service
CREATE SCHEMA course_db;      -- Course Service
CREATE SCHEMA assignment_db;  -- Assignment Service
CREATE SCHEMA event_service;  -- Event Service
CREATE SCHEMA club_db;        -- Club Service
CREATE SCHEMA post_db;        -- Post Service
CREATE SCHEMA gamification_db;-- Gamification Service
```

### Tables and Relationships

#### auth_db.users (main table)

```sql
CREATE TABLE auth_db.users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    roles VARCHAR(100) NOT NULL, -- "ROLE_STUDENT,ROLE_CLUB_OFFICIAL"
    status VARCHAR(50) DEFAULT 'ACTIVE', -- ACTIVE, SUSPENDED, DELETED
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### course_db.courses (courses)

```sql
CREATE TABLE course_db.courses (
    id UUID PRIMARY KEY,
    instructor_id UUID NOT NULL,
    code VARCHAR(20) UNIQUE,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    capacity INT,
    semester VARCHAR(20), -- "Spring2024", "Fall2024"
    cover_image_url VARCHAR(255),
    enrollment_mode VARCHAR(50), -- "DIRECT", "APPLICATION"
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Enrollment (many-to-many)
CREATE TABLE course_db.student_course_enrollments (
    id UUID PRIMARY KEY,
    student_id UUID NOT NULL,
    course_id UUID NOT NULL REFERENCES courses(id),
    enrolled_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(50) -- "ACTIVE", "COMPLETED", "WITHDRAWN"
);
```

#### post_db.posts & post_db.comments (social)

```sql
CREATE TABLE post_db.posts (
    id UUID PRIMARY KEY,
    author_id UUID NOT NULL,
    title VARCHAR(255),
    content TEXT,
    category VARCHAR(50),
    status VARCHAR(50) -- "DRAFT", "PUBLISHED", "ARCHIVED"
);

CREATE TABLE post_db.comments (
    id UUID PRIMARY KEY,
    post_id UUID NOT NULL REFERENCES posts(id),
    author_id UUID NOT NULL,
    parent_comment_id UUID, -- nested replies
    content TEXT,
    status VARCHAR(50) -- "PENDING", "APPROVED", "HIDDEN"
);

CREATE TABLE post_db.post_likes (
    post_id UUID NOT NULL REFERENCES posts(id),
    user_id UUID NOT NULL,
    PRIMARY KEY (post_id, user_id)
);
```

#### gamification_db.user_reputation (points)

```sql
CREATE TABLE gamification_db.user_reputation (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL UNIQUE,
    total_points INT DEFAULT 0,
    version INT DEFAULT 0, -- optimistic locking
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE gamification_db.point_history (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES user_reputation(user_id),
    action_type VARCHAR(50), -- "POST_PUBLISHED", "DAILY_LOGIN" etc.
    points INT,
    action_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at_date DATE -- for the daily limit check
);

-- Index: daily limit check per user
CREATE INDEX idx_point_history_user_action_date
ON gamification_db.point_history(user_id, action_type, created_at_date);

CREATE TABLE gamification_db.user_badges (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES user_reputation(user_id),
    badge_name VARCHAR(50),
    earned_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### club_db.clubs (clubs)

```sql
CREATE TABLE club_db.clubs (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(50),
    advisor_id UUID, -- advisor academician
    logo_url VARCHAR(255),
    founded_year INT,
    status VARCHAR(50) -- "ACTIVE", "ARCHIVED"
);

CREATE TABLE club_db.club_memberships (
    id UUID PRIMARY KEY,
    student_id UUID NOT NULL,
    club_id UUID NOT NULL REFERENCES clubs(id),
    role VARCHAR(50), -- "PRESIDENT", "VICE_PRESIDENT", "BOARD_MEMBER", "MEMBER"
    joined_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Schema Management

| Service | Tool | Strategy |
|--------|---------------|----------|
| auth-services | Flyway | SQL-first, version controlled |
| post-service | Flyway | SQL-first, version controlled |
| gamification-service | Flyway | SQL-first, 10 migrations |
| Others | Hibernate | `ddl-auto: update` (development) |

---

## 🔐 Security Architecture

### Layered Security Design

```
┌─────────────────────────────────────────────────────────────┐
│ LAYER 1: API Gateway (JWT validation)                       │
│  • AuthenticationFilter → checks the Authorization header   │
│  • Verifies the token signature (HMAC-SHA256)               │
│  • Expired tokens get 401 Unauthorized                      │
│  • Adds the X-Authenticated-User-* headers                  │
└──────┬──────────────────────────────────────────────────────┘
       ▼
┌─────────────────────────────────────────────────────────────┐
│ LAYER 2: Service-Level Authorization                        │
│  • @PreAuthorize("hasRole('ADMIN')")                        │
│  • @PreAuthorize("hasAnyRole('STUDENT','CLUB_OFFICIAL')")   │
│  • Spring Security configuration                            │
└──────┬──────────────────────────────────────────────────────┘
       ▼
┌─────────────────────────────────────────────────────────────┐
│ LAYER 3: Resource Ownership Check                           │
│  • X-Authenticated-User-Id ≠ resource owner → 403           │
│  • e.g. trying to edit someone else's post                  │
└──────┬──────────────────────────────────────────────────────┘
       ▼
┌─────────────────────────────────────────────────────────────┐
│ LAYER 4: Data Protection & Privacy                          │
│  • Passwords: hashed with BCrypt                            │
│  • Refresh tokens: stored in the database (deleted on logout)│
│  • HTTPS (production): TLS 1.3                              │
└─────────────────────────────────────────────────────────────┘
```

### JWT Token Structure

```json
// Header
{
  "alg": "HS256",
  "typ": "JWT"
}

// Payload
{
  "sub": "example@university.edu",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "roles": "ROLE_STUDENT,ROLE_CLUB_OFFICIAL",
  "iat": 1717689000,
  "exp": 1717692600  // expires one hour later
}

// Signature
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  SECRET_KEY
)
```

### Token Lifecycle

```
1. Sign-up / log-in
   POST /api/auth/login
   ↓
   Create a JWT (valid for 1 hour)
   Create a refresh token (valid for 7 days)
   Store it in the refresh_tokens table
   ↓
   {
     "accessToken": "eyJhbGc...",
     "refreshToken": "550e8400...",
     "tokenType": "Bearer",
     "expiresIn": 3600
   }

2. Protected request
   GET /api/users/profile/me
   Authorization: Bearer eyJhbGc...
   ↓
   API Gateway: validate the token
   ↓
   X-Authenticated-User-Id: 550e8400...
   X-Authenticated-User-Roles: ROLE_STUDENT

3. Token refresh (before the hour runs out)
   POST /api/auth/refresh
   Body: { "refreshToken": "550e8400..." }
   ↓
   Is the refresh token in the DB? Check
   Create a new accessToken
   ↓
   { "accessToken": "newEyJhbGc..." }

4. Log-out
   POST /api/auth/logout
   Body: { "refreshToken": "550e8400..." }
   ↓
   Delete it from the refresh_tokens table
   ↓
   { "message": "Logged out successfully" }
```

### Role-Based Access Control (RBAC)

| Role | Endpoints | Description |
|-----|--------------|----------|
| ROLE_STUDENT | Course enrollment, posting, assignment submission | Regular student |
| ROLE_ACADEMICIAN | Create courses, set assignments, post announcements | Academician |
| ROLE_ADMIN | All admin endpoints | System administrator |
| ROLE_CLUB_OFFICIAL | Create events, manage the club | Club official |
| ROLE_PENDING_CLUB_OFFICIAL | No access to most endpoints | Applicant |

---

## 🤖 AI Integration

### Setup and Models

```bash
# Download the models
docker exec ollama ollama pull llama3.1:8b      # Chat model (8B params)
docker exec ollama ollama pull nomic-embed-text # Embedding model (768 dimensions)

# Check
curl http://localhost:11434/api/tags

# Example response:
{
  "models": [
    {
      "name": "llama3.1:8b",
      "size": 2000000000,
      ...
    },
    {
      "name": "nomic-embed-text",
      ...
    }
  ]
}
```

### Spring AI Configuration

```yaml
# application.yml (llm-service)
spring:
  ai:
    ollama:
      base-url: http://ollama:11434

      # Chat model
      chat:
        options:
          model: llama3.1:8b
          temperature: 0.0      # deterministic (moderation)
          top_p: 0.1           # low variance
          num_predict: 128     # answers of at most 128 tokens
          num_ctx: 1024        # 1024-token context window

      # Embedding model (RAG)
      embedding:
        options:
          model: nomic-embed-text
          # produces 768-dimensional vectors
```

### RAG (Retrieval-Augmented Generation) Flow

```
┌────────────────────────────────────────┐
│ 1. INGESTION (at application startup)  │
└────────────────────────────────────────┘

ClubIngestionService @PostConstruct
    ↓
Read all clubs from the club_db.clubs table
    ↓
Build a Markdown text for each club:
    ┌─────────────────────────────────────────────┐
    │ Club name: AI Society                       │
    │ Category: Technology                        │
    │ Description: LLM, NLP, computer vision      │
    │ Meeting day: Tuesday 17:00                  │
    └─────────────────────────────────────────────┘
    ↓
Create a vector with the nomic-embed-text model
    ↓
SimpleVectorStore.add(new Document(content))
    ↓
Save to data/vector-store.json (~200KB)

┌────────────────────────────────────────┐
│ 2. QUERY (POST /api/ai/student-...)    │
└────────────────────────────────────────┘

Student → "Can you recommend clubs for someone interested in AI?"
    ↓
Intent detection:
    - Turkish stopwords and filler words REMOVED
    - Cleaned: "yapay zeka ilgi kulüp öner" (AI interest club recommend)
    ↓
"kulüp" (club) keyword found → ClubRecommendationService
    ↓
SimpleVectorStore.similaritySearch(query, topK=5)
    ↓
5 documents ranked by cosine similarity:
    1. "AI Society" (0.95)
    2. "Data Science Club" (0.87)
    3. "Robotics and Automation" (0.82)
    ...
    ↓
Extract club names with the META_NAME_PATTERN regex
    ↓
Clean with the Turkish stopword list
    ↓
Deduplicate with a LinkedHashSet
    ↓
LLM prompt:
    SYSTEM: "You are a Turkish education advisor"
    USER: "The student may be interested in these clubs: [list]"
    ↓
LLM (temperature=0, max 128 tokens) → answer
    ↓
Response: "I recommend these clubs..."
```

### Semantic Cache

```
┌──────────────────────────────────────────────┐
│ Semantic cache HIT (similarity > 0.90)       │
└──────────────────────────────────────────────┘

Query: "Clubs for someone interested in AI?"
    ↓
Search the Redis VectorStore:
    similaritySearch(query, topK=1, threshold=0.90)
    ↓
Similarity > 0.90 found!
    ↓
Return the cached response:
    metadata.cachedResponse = "AI Society..."
    ↓
Split the answer into words: ["AI", "Society", ...]
    ↓
Stream with Flux<String> at 50 ms intervals
    ↓
Frontend: simulated typing effect (no LLM call)

┌──────────────────────────────────────────────┐
│ Semantic cache MISS (similarity ≤ 0.90)      │
└──────────────────────────────────────────────┘

    ↓
Send to the LLM (real call)
    ↓
Spring AI: ChatClient.prompt().stream().content()
    ↓
Ollama HTTP stream response
    ↓
Send each token to the frontend over SSE
    ↓
Accumulate in a StringBuffer (full answer)
    ↓
onComplete() → write to Redis:
    {
      "content": "AI Society, ...",
      "metadata": {
        "type": "semantic_cache",
        "cachedResponse": "..."
      },
      "vector": [0.123, -0.456, ...] // 768d
    }
    ↓
The answer reaches the frontend as it streams
```

---

## 👨‍💻 Development Guide

### Adding a New Service

1. **Scaffold**
   ```bash
   mkdir backend/services/new-service
   touch backend/services/new-service/pom.xml
   ```

2. **pom.xml layout**
   ```xml
   <parent>
       <groupId>com.educonnect</groupId>
       <artifactId>educonnect-parent</artifactId>
       <version>1.0.0-SNAPSHOT</version>
       <relativePath>../../pom.xml</relativePath>
   </parent>
   <artifactId>new-service</artifactId>

   <dependencies>
       <!-- Spring Boot Web / WebFlux -->
       <dependency>
           <groupId>org.springframework.boot</groupId>
           <artifactId>spring-boot-starter-web</artifactId>
       </dependency>
       <!-- Spring Cloud -->
       <dependency>
           <groupId>org.springframework.cloud</groupId>
           <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
       </dependency>
       <!-- JPA (if you use a database) -->
       <dependency>
           <groupId>org.springframework.boot</groupId>
           <artifactId>spring-boot-starter-data-jpa</artifactId>
       </dependency>
   </dependencies>
   ```

3. **Application main class**
   ```java
   package com.educonnect.newservice;

   import org.springframework.boot.SpringApplication;
   import org.springframework.boot.autoconfigure.SpringBootApplication;
   import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

   @SpringBootApplication
   @EnableDiscoveryClient
   public class NewServiceApplication {
       public static void main(String[] args) {
           SpringApplication.run(NewServiceApplication.class, args);
       }
   }
   ```

4. **application.yml**
   ```yaml
   spring:
     application:
       name: new-service
     config:
       import: "configserver:http://localhost:8888"
     jpa:
       hibernate:
         ddl-auto: update

   eureka:
     client:
       service-url:
         defaultZone: http://localhost:8761/eureka/

   server:
     port: 8091
   ```

5. **Add it to `backend/pom.xml`**
   ```xml
   <modules>
       ...
       <module>services/new-service</module>
   </modules>
   ```

### Writing a REST Controller

```java
package com.educonnect.newservice.controller;

import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;
import java.util.UUID;

@RestController
@RequestMapping("/api/resource")
@RequiredArgsConstructor
public class ResourceController {

    private final ResourceService resourceService;

    @GetMapping
    public ResponseEntity<List<ResourceDTO>> getAll() {
        return ResponseEntity.ok(resourceService.getAll());
    }

    @GetMapping("/{id}")
    public ResponseEntity<ResourceDTO> getById(@PathVariable UUID id) {
        return ResponseEntity.ok(resourceService.getById(id));
    }

    @PostMapping
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<ResourceDTO> create(@RequestBody CreateResourceRequest req) {
        return ResponseEntity.status(201).body(resourceService.create(req));
    }

    @PutMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<ResourceDTO> update(
        @PathVariable UUID id,
        @RequestBody UpdateResourceRequest req
    ) {
        return ResponseEntity.ok(resourceService.update(id, req));
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Void> delete(@PathVariable UUID id) {
        resourceService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Writing a Service (JPA)

```java
package com.educonnect.newservice.service;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Service
@Transactional
@RequiredArgsConstructor
public class ResourceService {

    private final ResourceRepository repository;
    private final ResourceMapper mapper;

    public List<ResourceDTO> getAll() {
        return repository.findAll()
            .stream()
            .map(mapper::toDTO)
            .collect(Collectors.toList());
    }

    public ResourceDTO getById(UUID id) {
        return repository.findById(id)
            .map(mapper::toDTO)
            .orElseThrow(() -> new ResourceNotFoundException("ID: " + id));
    }

    public ResourceDTO create(CreateResourceRequest req) {
        Resource resource = new Resource();
        resource.setName(req.getName());
        resource.setDescription(req.getDescription());
        // ... other fields

        resource = repository.save(resource);
        return mapper.toDTO(resource);
    }
}
```

### Publishing a RabbitMQ Event

```java
@Service
@RequiredArgsConstructor
public class EventPublisherService {

    private final RabbitTemplate rabbitTemplate;

    public void publishResourceCreated(Resource resource) {
        rabbitTemplate.convertAndSend(
            "resource-exchange",                    // Exchange
            "resource.created",                     // Routing key
            new ResourceCreatedEvent(
                resource.getId(),
                resource.getName(),
                System.currentTimeMillis()
            )
        );
    }
}
```

### Listening to a RabbitMQ Event

```java
@Service
public class ResourceEventListener {

    @RabbitListener(queues = "resource-created-queue")
    public void handleResourceCreatedEvent(ResourceCreatedEvent event) {
        System.out.println("Resource created: " + event.getResourceId());
        // run the business logic
    }
}
```

### Writing a Feign Client

```java
@FeignClient(name = "external-service", url = "http://localhost:8080")
public interface ExternalServiceClient {

    @GetMapping("/api/data/{id}")
    ExternalDataDTO getData(@PathVariable("id") UUID id);

    @PostMapping("/api/data")
    @Headers("Content-Type: application/json")
    ExternalDataDTO createData(@RequestBody CreateExternalDataRequest req);
}
```

---

## ⚡ Performance Optimization

### 1. Redis Caching Strategy

```java
// Application-level cache
@Service
public class CourseService {

    @Cacheable(value = "courses", key = "#id")
    public CourseDTO getCourse(UUID id) {
        // avoids the database query
        return courseRepository.findById(id)
            .map(courseMapper::toDTO)
            .orElseThrow();
    }

    @CacheEvict(value = "courses", key = "#id")
    public void updateCourse(UUID id, UpdateCourseRequest req) {
        // evict from the cache, then update
        courseRepository.save(updatedCourse);
    }
}
```

### 2. Optimizing Database Queries

```java
// ❌ N+1 problem
List<Course> courses = courseRepository.findAll();
for (Course course : courses) {
    System.out.println(course.getInstructor().getName()); // a SELECT on every iteration
}

// ✅ Fix with eager loading
@Repository
public interface CourseRepository extends JpaRepository<Course, UUID> {

    @Query("SELECT c FROM Course c LEFT JOIN FETCH c.instructor")
    List<Course> findAllWithInstructor();
}

// ✅ Fix with projections
@Repository
public interface CourseRepository extends JpaRepository<Course, UUID> {

    @Query("SELECT new com.educonnect.dto.CourseDTO(c.id, c.name, c.instructor.name) FROM Course c WHERE c.id = :id")
    CourseDTO findDTOById(@Param("id") UUID id);
}
```

### 3. Asynchronous Processing

```java
@Service
public class NotificationService {

    @Async
    public void sendEmailAsync(String email, String subject, String content) {
        // the long-running work happens in the background
        mailSender.send(email, subject, content);
        // the request thread is not blocked
    }
}
```

### 4. Pagination (Instead of Infinite Scroll)

```java
@GetMapping("/api/posts")
public ResponseEntity<Page<PostDTO>> getPosts(
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "10") int size,
    @RequestParam(defaultValue = "createdAt") String sortBy
) {
    Pageable pageable = PageRequest.of(page, size, Sort.by(sortBy).descending());
    Page<PostDTO> posts = postService.findAll(pageable);
    return ResponseEntity.ok(posts);
}
```

### 5. API Composition Optimization

```java
// ❌ Sequential (slow)
public AggregatedData getAggregated(UUID userId) {
    UserData user = userService.getUser(userId);                 // 100ms
    GamificationData gam = gamificationService.getData(userId);  // 150ms
    PostData posts = postService.getPosts(userId);               // 200ms
    // Total: 450ms
    return aggregate(user, gam, posts);
}

// ✅ Feign calls in parallel
@Async
private CompletableFuture<UserData> getUserAsync(UUID id) {
    return CompletableFuture.completedFuture(
        userClient.getUser(id)
    );
}

public AggregatedData getAggregated(UUID userId) {
    CompletableFuture<UserData> userFuture = getUserAsync(userId);           // parallel
    CompletableFuture<GamificationData> gamFuture = getGamificationAsync(userId);
    CompletableFuture<PostData> postFuture = getPostsAsync(userId);

    CompletableFuture.allOf(userFuture, gamFuture, postFuture).join();
    // Total: ~200ms (the slowest call)

    return aggregate(
        userFuture.join(),
        gamFuture.join(),
        postFuture.join()
    );
}
```

---

## 🐛 Troubleshooting

### Docker Containers Do Not Start

```bash
# Check the logs
docker compose logs postgres
docker compose logs redis
docker compose logs rabbitmq

# Show container details
docker ps -a

# Reset container state
docker compose down -v  # deletes the volumes
docker compose up -d    # start again
```

### PostgreSQL Connection Error

```
com.zaxxer.hikari.HikariDataSource - HikariPool-1 - Exception during pool initialization
```

```bash
# Connect to the PostgreSQL container
docker exec -it educonnect-postgres psql -U eduadmin -d educonnect

# Check whether the database exists
\l

# Create the schemas
CREATE SCHEMA auth_db;
CREATE SCHEMA user_db;
# ... and so on

# Exit
\q
```

### JWT Token Validation Error

```
io.jsonwebtoken.ExpiredJwtException: JWT expired at
```

**Fix**: use the refresh token
```bash
POST http://localhost:8080/api/auth/refresh
Body: {
  "refreshToken": "550e8400-e29b-41d4-a716-446655440000"
}
```

### RabbitMQ Connection Error

```
com.rabbitmq.client.Connection - Could not open socket to 127.0.0.1:5672
```

```bash
# Is the RabbitMQ container running?
docker ps | grep rabbitmq

# Is the RabbitMQ Management UI reachable?
curl http://localhost:15672/api/overview -u guest:guest

# Container logs
docker logs educonnect-rabbitmq
```

### MinIO Bucket Not Found

```bash
# Open a shell in the MinIO container
docker exec -it educonnect-minio /bin/sh

# Create buckets with mc (CLI)
mc alias set minio http://localhost:9000 minioadmin minioadmin
mc mb minio/profile-pictures
mc mb minio/course-covers
```

### Ollama Model Loading Error

```bash
# List the models
docker exec ollama ollama list

# Download a model (try again)
docker exec ollama ollama pull llama3.1:8b

# Ollama service logs
docker logs ollama

# Ping the Ollama API
curl -X POST http://localhost:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.1:8b",
    "prompt": "Hello"
  }'
```

### Microservice Port Conflict

```bash
# Show ports in use
lsof -i :8080
lsof -i :8081
lsof -i :5432

# Kill the process (macOS)
kill -9 <PID>

# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F
```

---

## 📖 API Documentation

### Authentication Endpoints

#### 1. Register

```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "student@university.edu",
  "password": "SecurePassword123!",
  "firstName": "John",
  "lastName": "Doe"
}

Response 201:
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "student@university.edu",
  "roles": ["ROLE_STUDENT"],
  "status": "ACTIVE"
}
```

#### 2. Login

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "student@university.edu",
  "password": "SecurePassword123!"
}

Response 200:
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "550e8400-e29b-41d4-a716-446655440000",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

#### 3. Student Account Request (with documents)

```http
POST /api/auth/request/student-account
Content-Type: multipart/form-data

Form Data:
- email: "newstudent@university.edu"
- password: "Password123!"
- firstName: "Jane"
- lastName: "Smith"
- studentDocument: <PDF file>

Response 201:
{
  "requestId": "550e8400...",
  "status": "PENDING",
  "message": "Your application has been submitted"
}
```

### Course Endpoints

#### Get All Courses

```http
GET /api/courses?page=0&size=10&sort=name,asc
Authorization: Bearer <TOKEN>

Response 200:
{
  "content": [
    {
      "id": "550e8400...",
      "code": "CS101",
      "name": "Introduction to Computer Science",
      "instructor": "Dr Ahmed",
      "capacity": 50,
      "enrolledCount": 45
    }
  ],
  "totalElements": 25,
  "totalPages": 3,
  "currentPage": 0
}
```

#### Create Course (Academician)

```http
POST /api/courses
Authorization: Bearer <TOKEN>
Content-Type: multipart/form-data

Form Data:
- code: CS202
- name: Advanced Algorithms
- description: Deep dive into algo
- capacity: 30
- semester: Spring2024
- coverImage: <PNG/JPG file>

Response 201:
{
  "id": "550e8400...",
  "code": "CS202",
  "name": "Advanced Algorithms",
  "instructorId": "550e8400..."
}
```

#### Enroll Students in a Course

```http
POST /api/courses/{courseId}/enroll-student
Authorization: Bearer <TOKEN>
Content-Type: application/json

{
  "studentIds": [
    "550e8400-e29b-41d4-a716-446655440001",
    "550e8400-e29b-41d4-a716-446655440002"
  ]
}

Response 200:
{
  "enrolledCount": 2,
  "message": "Students enrolled successfully"
}
```

### Post (Social) Endpoints

#### Create Post

```http
POST /api/posts
Authorization: Bearer <TOKEN>
Content-Type: application/json

{
  "title": "My First Post",
  "content": "# Hello World\n This is my first blog post",
  "category": "Technology",
  "status": "PUBLISHED"
}

Response 201:
{
  "id": "550e8400...",
  "title": "My First Post",
  "authorId": "550e8400...",
  "createdAt": "2024-06-01T10:30:00Z",
  "likeCount": 0,
  "commentCount": 0
}
```

#### Like Post (Idempotent)

```http
PUT /api/posts/{postId}/likes
Authorization: Bearer <TOKEN>

Response 200:
{
  "liked": true,
  "likeCount": 42
}

# Called again:
PUT /api/posts/{postId}/likes
Authorization: Bearer <TOKEN>

Response 200:
{
  "liked": false,    # like removed
  "likeCount": 41
}
```

### Gamification Endpoints

#### Get Leaderboard

```http
GET /api/gamification/leaderboard?limit=20
Authorization: Bearer <TOKEN>

Response 200:
{
  "leaderboard": [
    {
      "rank": 1,
      "userId": "550e8400...",
      "userName": "John Doe",
      "totalPoints": 5420,
      "badges": ["First Step", "Profile Complete"],
      "profilePicture": "https://minio.../profile/..."
    },
    {
      "rank": 2,
      "userId": "550e8400...",
      "userName": "Jane Smith",
      "totalPoints": 4850,
      "badges": ["First Step", "Fortnight Warrior"]
    }
  ]
}
```

### AI Endpoints

The assistant works in Turkish; the examples below keep the Turkish request and response, with English in the comments.

#### Student Assistant

```http
POST /api/ai/student-assistant
Authorization: Bearer <TOKEN>
Content-Type: application/json

{
  "message": "Bana yapay zekaya ilgi duyan bir kulüp önerir misin?"
  # "Can you recommend a club for someone interested in AI?"
}

Response 200:
{
  "response": "Yapay Zekâ Topluluğu şu programları sunmaktadır:\n
             - Makine Öğrenmesi Atölyesi\n
             - Doğal Dil İşleme Semineri\n...",
  # "The AI Society offers: a machine learning workshop, an NLP seminar, ..."
  "intent": "CLUB_RECOMMENDATION",
  "processingTimeMs": 1240
}
```

#### Unified Agent (Streaming)

```http
POST /api/ai/agent
Authorization: Bearer <TOKEN>
Content-Type: application/json
Accept: text/event-stream

{
  "message": "Kurs başvurusu nasıl yapabilirim?",
  # "How do I apply to a course?"
  "streaming": true
}

Response 200 (text/event-stream), one token per event:
data: "Kurs"
data: " başvurusu"
data: " için"
data: " şu"
data: " adımları"
data: " izleyin"
data: ":..."
```

---

## 📊 Metrics & Monitoring

### Actuator Endpoints

```bash
# Health check
GET http://localhost:8081/actuator/health

# Metrics
GET http://localhost:8081/actuator/metrics

# Specific metric
GET http://localhost:8081/actuator/metrics/http.server.requests

# Environment info
GET http://localhost:8081/actuator/env
```

---

## 🤝 Contributing

### Git Workflow

```bash
# 1. Create a feature branch
git checkout -b feature/new-capability

# 2. Make your changes and commit
git add .
git commit -m "feat: add new capability description"

# 3. Push the branch
git push origin feature/new-capability

# 4. Open a pull request on GitHub
# → request a code review

# 5. Merge once approved
```

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

Example:
```
feat(gamification): add fortnight warrior badge

- Added daily login streak tracking
- Implemented 14-day badge logic
- Added Flyway migration V9

Fixes #123
```

**Types**: feat, fix, docs, style, refactor, perf, test, chore

---

## 📄 License & Resources

- **License**: MIT

---

## 📞 Contact & Support

For questions:
- GitHub Issues: bug reports and feature requests
- Email: [ahmetberkeciftci@gmail.com]

---

<div align="center">

**⭐ If you like this project, don't forget to give it a star!**

Made with ❤️ by [Ahmet Berke Çiftçi]

**Happy Coding! 🚀**

</div>
