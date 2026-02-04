# Docker Swarm WordPress Deployment with Secure Stack Configuration

## Overview
This project demonstrates a production-aligned deployment of WordPress and MySQL using **Docker Swarm with Docker Stack**, with a focus on declarative orchestration, service resiliency, and secure configuration management.

The system is designed to mirror real operational workflows: establishing a stable, stack-based deployment and then **hardening the configuration by introducing Docker Secrets**, without modifying the underlying architecture or service topology.

---

## Architecture Summary

**Core components**
- Docker Swarm (multi-node orchestration)
- Docker Stack (declarative service deployment)
- WordPress (stateless application tier)
- MySQL (stateful data tier)
- Overlay networks (frontend / backend segmentation)
- Docker Secrets (secure credential management)
- Persistent volumes (database durability)

**Traffic flow**
- External HTTP traffic enters the Swarm routing mesh on port 80
- Requests are load-balanced across multiple WordPress replicas
- WordPress communicates with MySQL over an isolated backend network
- Database credentials are injected securely at runtime
- MySQL data persists independently of container lifecycles

---

## Stack-Based Deployment Strategy

### Declarative Orchestration with Docker Stack
Services are deployed using **Docker Stack**, defining desired state through a Compose specification rather than imperative CLI commands.

This approach provides:
- Reproducible and repeatable deployments
- Clear separation of configuration and runtime state
- Version-controlled infrastructure definitions
- Consistent behavior across environments

Docker Swarm assumes responsibility for scheduling, service discovery, load balancing, and task recovery.

---

### Service Design
The system intentionally separates stateless and stateful workloads:

- **WordPress**
  - Runs as multiple replicas for horizontal scalability and availability
  - Served via the Swarm routing mesh on port 80
  - Tolerates container or node failures without service interruption

- **MySQL**
  - Runs as a single constrained replica to preserve data consistency
  - Uses a persistent volume for durable storage
  - Placement constraints ensure predictable data locality

This separation aligns with common production patterns where application tiers scale independently from data tiers.

---

### Network Segmentation
Two overlay networks enforce traffic boundaries:

- **Frontend network** for externally accessible services
- **Backend network** for internal database communication

Services attach only to the networks they require, reducing exposure and limiting blast radius.

---

## Security Pivot: Introducing Docker Secrets

### Rationale
While the initial stack deployment establishes functional and resilient services, production environments require stronger guarantees around sensitive configuration handling.

The deployment therefore pivots to a **secrets-backed configuration model** using Docker Secrets.

---

### Secure Configuration Management
All sensitive values, including database credentials, are stored and injected using **Docker Secrets**.

Characteristics of this approach:
- Secrets are encrypted at rest
- Mounted only into authorized services at runtime
- Referenced using `*_FILE` environment variables
- Never stored in plaintext configuration files or version control

This improves the security posture without altering service definitions, scaling behavior, or network topology.

---

### Incremental Hardening Without Architectural Churn
The introduction of secrets does not require redesigning the system.

- The same Docker Stack deployment model is retained
- Core service architecture remains unchanged
- Only the configuration injection mechanism evolves

This reflects real-world operational practice: **hardening systems incrementally while maintaining stability and predictability**.

---

## Resilience and Operational Characteristics
- WordPress replicas are automatically rescheduled upon failure
- Docker Swarm provides native service discovery and load balancing
- Database state persists independently of container lifecycles
- Secrets are scoped strictly to services that require them

The system recovers from container-level failures without manual intervention.

---

## What This Project Demonstrates
- Declarative orchestration using Docker Stack
- Secure secret management with Docker Secrets
- Stateless and stateful workload separation
- Network isolation strategies
- Production-oriented container architecture
- Incremental security hardening aligned with operational best practices

---

## Repository Contents
- `docker-compose.yml` — stack-based service definition
- `docker-compose.secrets.yml` — secrets-backed secure configuration
- `validation-screenshots/` — evidence of successful deployment, service health, scaling, and accessibility
- `README.md` — architecture and design rationale

---

## Final Note
This project emphasizes **system design, operational maturity, and security posture** rather than tooling demonstrations.

The progression from a functional Docker Stack deployment to a hardened, secrets-based configuration reflects how real containerized systems are built, evolved, and secured in production environments.
