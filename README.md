# Farming Game Microservices on Kubernetes

A containerized farming simulation game deployed as a set of microservices on Kubernetes. The project demonstrates microservices architecture, containerization, Kubernetes deployment, and comprehensive testing of service resilience, logging, and data flow, enhanced with Redis for caching and real-time features.

## Features

- **Microservices Architecture**: Decoupled services (Auth, Game Logic, Economy, User Profile) for scalability and maintainability.
- **Containerized Deployment**: Each service packaged in lightweight containers using Podman.
- **Kubernetes Orchestration**: Managed deployment, scaling, and service discovery using Kubernetes.
- **Configuration Management**: Helm charts for easy deployment and configuration management.
- **Caching & Sessions**: Redis for efficient session management, caching, and leaderboards.
- **Resilience Testing**: Verified service recovery, scaling, and fault tolerance under various failure scenarios.
- **Log Aggregation**: Centralized logging for monitoring and debugging across all services.
- **Data Flow Validation**: Ensured data consistency and integrity across services and the PostgreSQL database.
- **API Testing**: Comprehensive testing of inter-service communication and external API endpoints using Postman.

## Architecture

- **Auth Service**: Handles user registration, login, JWT generation (FastAPI).
- **Game Logic Service**: Manages core farming mechanics (planting, harvesting, animal care) (FastAPI).
- **Economy Service**: Handles buying, selling, inventory management (FastAPI).
- **User Profile Service**: Manages player profiles, farm state, progression (FastAPI).
- **Database Service**: PostgreSQL database for persistent data storage.
- **Cache Service**: Redis for sessions, caching, and leaderboards.
- **Frontend Service**: Nginx to serve static frontend files (optional).

## Core Endpoints

### Auth Service
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/logout`

### Game Logic Service
- `POST /game/plant`
- `POST /game/harvest`
- `POST /game/collect-animal-product`
- `GET /game/farm-state`

### Economy Service
- `POST /economy/buy`
- `POST /economy/sell`
- `GET /economy/inventory`
- `GET /economy/market-prices`

### User Profile Service
- `GET /users/me`
- `PUT /users/me`
- `GET /users/{user_id}/farm`

## QA Focus Areas

- **Resilience Testing**: Tested pod failures, scaling up/down, and network partitions using `kubectl`.
- **Health Checks**: Validated Kubernetes liveness and readiness probes.
- **Log Aggregation**: Verified logs are properly collected and searchable via `kubectl logs`.
- **Data Flow Validation**: Ensured data consistency across services and database using SQL queries.
- **API Testing**: Tested inter-service communication and external API endpoints using Postman.
- **Configuration Management**: Tested environment variables and ConfigMaps via Helm.
- **Caching Validation**: Verified Redis cache performance and invalidation.
- **Performance Testing**: Load tested system with simulated concurrent users.

## Deployment

1. **Containerization**: Services built into containers using Podman.
2. **Kubernetes Deployment**: Deployed to a Kubernetes cluster using Helm charts.
3. **Service Discovery**: Services communicate via internal Kubernetes DNS.
4. **Database Setup**: PostgreSQL deployed as a StatefulSet with persistent storage.
5. **Cache Setup**: Redis deployed for caching and session management.

## Technologies Used

- **Container Runtime**: Podman
- **Container Orchestration**: Kubernetes
- **Service Discovery & Configuration**: Helm
- **Backend Framework**: FastAPI (multiple services)
- **Database**: PostgreSQL
- **Cache**: Redis
- **API Protocols**: REST API
- **Query Language**: SQL
- **Kubernetes CLI**: kubectl
- **API Testing**: Postman
- **Version Control**: Git

## QA Testing Performed

- **Resilience**: Simulated pod failures and verified auto-healing.
- **Scaling**: Tested horizontal pod autoscaling (HPA).
- **Logging**: Verified log collection and querying capabilities.
- **Data Consistency**: Performed SQL checks to validate data integrity across services.
- **API Endpoints**: Tested all external and inter-service API calls.
- **Network Policies**: Verified service-to-service communication rules.
- **Configuration**: Tested Helm value overrides and ConfigMap updates.
- **Caching**: Verified Redis performance and cache invalidation.
- **Performance**: Load tested with concurrent users.

## Project Description

Microservices QA on Kubernetes
Tested resilience, logs, and data flow in a Kubernetes-deployed farming game system using kubectl and SQL.

Kubernetes
FastAPI
REST API
SQL
kubectl
Helm
Podman
Postman
Redis
