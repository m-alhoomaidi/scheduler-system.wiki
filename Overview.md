# Welcome to the Scheduler System Wiki

This wiki provides in-depth documentation for the Scheduler System, a distributed backend application designed for managing and executing scheduled tasks.

## Project Overview

The primary goal of this project is to create a robust, scalable, and production-ready backend system that follows modern microservices architecture principles. The system allows authenticated users to register tasks that are then processed in the background by a dedicated internal service.

This project serves as a practical demonstration of several key backend technologies and concepts, including:
-   **Microservices Architecture:** Decoupling responsibilities into specialized services.
-   **API Design:** Using REST for public-facing communication and gRPC for internal, high-performance communication.
-   **Secure by Design:** Implementing authentication and secure communication patterns.
-   **Observability:** Logging critical information for monitoring and debugging.
-   **Containerization:** Ensuring consistent and reproducible deployments with Docker.

---

## Architecture Deep Dive

The system is composed of two core microservices, each with a distinct role. They communicate over a Docker network, with the public API acting as the gateway and the internal engine handling the core logic.

### 1. `scheduler-api` (Public Gateway)
-   **Language/Framework:** Node.js with NestJS
-   **Description:** This is the public entry point to our system. It exposes a RESTful API that clients can interact with. Its main purpose is to handle user-facing concerns like authentication, input validation, and request routing. It does not perform the actual task scheduling itself; instead, it acts as a client to the `scheduler-engine`.
-   **Database:** **MongoDB** is used here for its flexible schema, which is ideal for storing API logs. Every incoming request and its corresponding response is logged to a dedicated collection for auditing and debugging purposes.
-   **Key Responsibilities:**
    -   Exposing REST endpoints (`/api/v1/...`).
    -   Validating user credentials and issuing JSON Web Tokens (JWT).
    -   Handling user session timeout. 
    -   Protecting endpoints using JWT authentication guards.
    -   Receiving task creation requests and making a gRPC call to the `scheduler-engine`.
    -   Providing interactive API documentation with Swagger/OpenAPI.

### 2. `scheduler-engine` (Internal Worker)
-   **Language/Framework:** Java with Spring Boot
-   **Description:** This service is the workhorse of the system. It is purely internal and does not expose any public HTTP endpoints for business logic. Its sole communication interface is through gRPC. It is responsible for the persistence and "execution" of the scheduled tasks.
-   **Database:** **PostgreSQL** is used for its relational integrity and reliability, making it a solid choice for storing structured task data.
-   **Key Responsibilities:**
    -   Exposing a gRPC server with methods like `RegisterTask` and `DeleteTask`.
    -   Storing and retrieving task data from the PostgreSQL database.
    -   Simulating a background job by logging a task's message to the console every 5 seconds.

---

## Technology Stack

| Category           | Technology                               | Purpose                                      |
| ------------------ | ---------------------------------------- | -------------------------------------------- |
| **Backend**        | Node.js (NestJS), Java (Spring Boot)     | Service implementation                       |
| **Databases**      | PostgreSQL, MongoDB, Redis               | Task persistence, logging, and session management |
| **Communication**  | REST (HTTP), gRPC                        | Public and internal API protocols            |
| **Containerization** | Docker, Docker Compose                   | Building and orchestrating services          |
| **Authentication** | JWT (JSON Web Tokens)                    | Securing API endpoints                       |
| **CI/CD**          | GitHub Actions                           | Automated linting, testing, and builds       |

---