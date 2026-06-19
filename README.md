# Awesome Learn: System Design [![Awesome Learn](https://srv-cdn.himpfen.io/badges/awesome-learn/awesomelearn-flat.svg)](https://github.com/brandonhimpfen/awesome-learn)

[![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) 

A curated and structured learning path for System Design.

This repository is part of the Awesome Learn ecosystem. It is designed to help learners move from fundamentals to practical application through a clear, progressive path.

## Template Principles

This learning path follows a simple philosophy:

- Structured over exhaustive
- Curated over crowded
- Progressive over flat
- Practical over theoretical

The goal is not to collect every system design resource, but to guide learners through a meaningful sequence from core concepts to real-world architecture tradeoffs.

## How to Use This Template

Use this repository as a guided path for learning system design.

Start with the foundations, then move through storage, networking, scalability, reliability, observability, and applied architecture practice.

You do not need to complete every resource. Focus on understanding the concepts, building small designs, and explaining your tradeoffs clearly.

## Learning Path

### 1. Introduction

System design is the practice of planning how software systems are structured, scaled, operated, and evolved.

It connects many areas of software engineering, including databases, networking, APIs, caching, queues, distributed systems, reliability, security, observability, and product constraints.

A strong system design learner should be able to answer questions such as:

- What problem is the system solving?
- What are the functional and non-functional requirements?
- What data needs to be stored, read, updated, or deleted?
- Where are the bottlenecks likely to appear?
- What tradeoffs are being made between simplicity, speed, cost, reliability, and scale?

System design is not about memorizing one perfect architecture. It is about making reasoned decisions under constraints.

### 2. Key Areas to Understand

System design includes several connected areas. These topics appear throughout the learning path.

- Requirements and constraints: understanding what the system must do and what limits it must respect.
- APIs and interfaces: defining how users, clients, services, and systems interact.
- Data modeling: deciding what data exists, how it relates, and how it changes over time.
- Storage systems: choosing between relational databases, document stores, key-value stores, search indexes, object storage, and other options.
- Caching: reducing latency and load through carefully placed temporary storage.
- Scaling: increasing capacity through vertical scaling, horizontal scaling, partitioning, replication, and load balancing.
- Messaging and queues: handling asynchronous work, background jobs, event flows, and service decoupling.
- Distributed systems: reasoning about consistency, availability, consensus, coordination, and failure.
- Reliability: designing for retries, timeouts, failover, backups, disaster recovery, and graceful degradation.
- Observability: using logs, metrics, traces, alerts, and dashboards to understand system behavior.
- Security and privacy: protecting systems, data, credentials, users, and operational boundaries.
- Cost and operations: balancing technical quality with maintainability, complexity, and budget.

### 3. Foundations

Begin by learning how to describe a system before choosing tools.

Core concepts:

- Functional requirements
- Non-functional requirements
- Users and traffic patterns
- Reads, writes, latency, and throughput
- Availability and reliability
- State, data flow, and service boundaries
- Back-of-the-envelope estimation
- Tradeoff analysis

Recommended starting exercises:

- Describe the requirements for a URL shortener.
- Estimate traffic for a small social feed.
- Sketch the request flow for a basic file upload service.
- Compare a monolith and a service-based architecture for the same product.

Good foundational resources:

- [System Design Primer](https://github.com/donnemartin/system-design-primer) - A widely used introduction to common system design concepts, patterns, and interview-style examples.
- [High Scalability](http://highscalability.com/) - Case studies and articles about large-scale systems and architecture decisions.
- [Martin Fowler: Software Architecture Guide](https://martinfowler.com/architecture/) - Clear writing on architecture concepts, patterns, and tradeoffs.

### 4. Intermediate Understanding

After the basics, connect individual components into complete systems.

Key topics:

- Load balancers and reverse proxies
- API gateways
- Rate limiting
- Relational and non-relational databases
- Database indexes
- Replication
- Sharding and partitioning
- Read replicas
- Cache-aside and write-through caching
- Content delivery networks
- Queues and background workers
- Event-driven architecture
- Idempotency
- Consistency models
- Timeouts, retries, and circuit breakers

Practice prompts:

- Design a notification service that supports email, SMS, and push messages.
- Design a search autocomplete service.
- Design a photo upload and processing pipeline.
- Design an API rate limiter.
- Design a simple analytics event pipeline.

Useful resources:

- [Designing Data-Intensive Applications](https://dataintensive.net/) - A core book for understanding storage, replication, consistency, batch processing, and distributed systems.
- [AWS Architecture Center](https://aws.amazon.com/architecture/) - Reference architectures and practical design guidance for cloud systems.
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) - Guidance on reliability, operational excellence, security, cost, and performance.

### 5. Practical Application

System design becomes useful when learners can apply concepts to realistic scenarios.

When designing a system, follow a simple process:

1. Clarify the problem.
2. Define functional requirements.
3. Define non-functional requirements.
4. Identify users, clients, and external systems.
5. Estimate scale and traffic.
6. Define data models.
7. Sketch APIs and core flows.
8. Choose storage and caching strategies.
9. Design background processing and async workflows.
10. Address reliability, observability, security, and failure cases.
11. Explain tradeoffs and alternatives.

Systems to practice:

- URL shortener
- Pastebin-style text sharing service
- File storage service
- News feed
- Chat application
- Video processing platform
- Ride matching system
- Ticket booking system
- Feature flag service
- Metrics collection system
- Distributed job scheduler
- E-commerce checkout system

For each system, write down:

- Requirements
- Major components
- Data model
- API shape
- Scaling strategy
- Failure modes
- Security concerns
- Observability plan
- Tradeoffs

### 6. Projects

Projects should be small enough to build, but realistic enough to teach architectural thinking.

#### Project 1: URL Shortener

Build a service that creates short links and redirects users to original URLs.

Learn:

- API design
- Database modeling
- Unique ID generation
- Redirect latency
- Abuse prevention
- Basic analytics

#### Project 2: Notification System

Build a service that accepts notification requests and sends them through multiple channels.

Learn:

- Queues
- Background workers
- Retries
- Idempotency
- Failure handling
- Provider abstraction

#### Project 3: File Upload Pipeline

Build a service that uploads files, stores metadata, and processes files asynchronously.

Learn:

- Object storage
- Metadata storage
- Async processing
- Worker queues
- Access control
- Observability

#### Project 4: Rate Limiter

Build a reusable rate limiter for an API.

Learn:

- Token bucket and leaky bucket algorithms
- Redis or in-memory counters
- Distributed state
- Client identity
- Edge cases

#### Project 5: Activity Feed

Build a small feed system that stores user activity and displays recent items.

Learn:

- Fan-out models
- Read/write tradeoffs
- Caching
- Pagination
- Ranking basics
- Data retention

### 7. Resources

Curated list of high-quality resources.

#### Books

- [Designing Data-Intensive Applications](https://dataintensive.net/) - Essential reading for databases, distributed systems, consistency, and data architecture.
- [Site Reliability Engineering](https://sre.google/books/) - Free Google book on reliability, operations, incident response, and production systems.
- [Building Microservices](https://samnewman.io/books/building_microservices/) - Practical guidance on service boundaries, deployment, communication, and tradeoffs.

#### Courses and Guides

- [System Design Primer](https://github.com/donnemartin/system-design-primer) - A practical open-source learning guide with system design concepts and examples.
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) - A framework for thinking about operational excellence, security, reliability, performance, cost, and sustainability.
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) - A structured framework for designing and operating cloud systems.

#### Architecture References

- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) - Patterns, reference architectures, and cloud design guidance.
- [Cloud Design Patterns](https://learn.microsoft.com/azure/architecture/patterns/) - Common patterns for reliability, messaging, data, and resiliency.
- [Martin Fowler](https://martinfowler.com/) - Architecture essays and patterns written for working software teams.

#### Practice and Case Studies

- [High Scalability](http://highscalability.com/) - Articles and case studies on large-scale systems.
- [Engineering Blogs](https://github.com/kilimchoi/engineering-blogs) - A curated list of engineering blogs from technology companies.
- [The Architecture of Open Source Applications](https://aosabook.org/en/) - Essays explaining how real systems are designed and built.

#### Tools to Understand

These tools are not required at the beginning, but they commonly appear in system design discussions.

- PostgreSQL
- MySQL
- Redis
- Elasticsearch / OpenSearch
- Kafka
- RabbitMQ
- NGINX
- Envoy
- Docker
- Kubernetes
- Prometheus
- Grafana
- OpenTelemetry

### 8. Next Steps

After completing this path, continue by building stronger depth in adjacent areas.

Recommended next learning paths:

- Databases
- Distributed Systems
- Cloud Architecture
- DevOps
- Site Reliability Engineering
- API Design
- Data Engineering
- Cybersecurity

Ways to keep improving:

- Write short architecture documents for systems you use every day.
- Read engineering blogs and identify tradeoffs, not just technologies.
- Build small versions of common systems.
- Practice explaining designs out loud.
- Review incident reports to understand how systems fail.
- Compare simple and complex solutions before choosing an architecture.

## Contribution Guidelines

Please read CONTRIBUTING.md before submitting changes.

Contributions should improve clarity, correctness, structure, or learning value. This repository should remain curated and progressive, not exhaustive.

## License

This list is licensed under Creative Commons Zero v1.0 Universal.
