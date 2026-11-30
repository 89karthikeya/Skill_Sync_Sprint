# SkillSync – Mentor & Learner Platform Backend

A Spring Boot microservices backend for a mentor–learner platform where users can discover mentors, book sessions, join study groups, post reviews, and receive notifications.

I built this project to practice real-world microservices architecture with Java 17, Spring Boot 3, Spring Cloud, JWT authentication, and event-driven messaging.

## Tech Stack

- **Language & Framework:** Java 17, Spring Boot 3.2.3, Spring Cloud 2023.0.0
- **Service Discovery & Routing:** Netflix Eureka, Spring Cloud Gateway, Spring Cloud Config Server
- **Security:** JWT (`jjwt`), Spring Security
- **Messaging & Caching:** RabbitMQ, Redis
- **API Docs:** Springdoc OpenAPI (Swagger)
- **Containers & Monitoring:** Docker, Docker Compose, Zipkin, Prometheus, Grafana

## Services Included

| Service | Purpose |
| :--- | :--- |
| `config-server` | Centralized configuration for all microservices |
| `eureka-server` | Service registry and discovery |
| `api-gateway` | Single entry point, routing, and JWT validation |
| `auth-service` | User registration, login, and JWT token generation |
| `user-service` | User profile management |
| `mentor-service` | Mentor profiles and discovery |
| `skill-service` | Skills catalog and tagging |
| `session-service` | 1:1 session booking and scheduling |
| `group-service` | Peer learning groups |
| `review-service` | Ratings and feedback for sessions/mentors |
| `notification-service` | Event-driven notifications via RabbitMQ |

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- Docker & Docker Compose (for Redis, RabbitMQ, Zipkin, Prometheus, Grafana)

### 1. Start supporting infrastructure

```bash
docker compose up -d redis rabbitmq zipkin
```

### 2. Build the project

```bash
mvn clean install -DskipTests
```

### 3. Run the services

Start the core infrastructure services first, then the domain services:

1. `config-server`
2. `eureka-server`
3. `api-gateway`
4. `auth-service`, `user-service`, `mentor-service`, `skill-service`, `session-service`, `group-service`, `review-service`, `notification-service`

You can run any service individually with:

```bash
mvn -pl <service-name> spring-boot:run
```

## Author

**PVSS. Karthikeya**
- GitHub: [@89karthikeya](https://github.com/89karthikeya)
- LinkedIn: [karthikeya-pasala-555620309](https://www.linkedin.com/in/karthikeya-pasala-555620309/)
- Email: luckyoct16@gmail.com
