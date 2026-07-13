# LaunchPad

## Volume I

# System Design & Architecture

Version 1.0

Backend & Distributed Systems Academy

---

## Table of Contents

Chapter 1. Introduction

Chapter 2. Why Feature Flag Platforms Exist

Chapter 3. Requirements Engineering

Chapter 4. High Level Architecture

Chapter 5. Component Design

Chapter 6. Technology Selection

Chapter 7. System Workflows

Chapter 8. Data Flow

Chapter 9. Scalability Strategy

Chapter 10. Failure Model

Chapter 11. Deployment Architecture

Chapter 12. Project Roadmap

---

# Chapter 1

# Introduction

Imagine you are an engineer working on the iPhone Settings application.

Apple is preparing a brand new WiFi feature.

The feature should not be visible to every user immediately.

Instead,

- employees should see it first
- then 1% of users
- then 10%
- then 25%
- eventually everyone

If something goes wrong,

Apple wants to disable the feature

without deploying new software.

That sounds simple.

It is not.

The moment you have

- millions of devices
- thousands of servers
- hundreds of applications
- multiple regions
- many independent teams

you have a distributed systems problem.

How do all of those applications know the feature changed?

How quickly?

What happens if Redis fails?

What if half the servers receive the update?

What if a client is offline?

What if two engineers edit the same flag at the same time?

What if a bad rollout reaches 10 million users before anyone notices?

These are the problems that feature flag systems solve.

## 1.1 Learning Goals

This project is not really about feature flags.

Feature flags are the vehicle.

The real objectives are:

- distributed caching
- cache invalidation
- optimistic locking
- deterministic hashing
- configuration propagation
- pub/sub messaging
- low latency backend design
- API design
- relational data modeling
- Redis data modeling
- production deployment
- observability
- failure recovery
- testable backend architecture

These concepts appear repeatedly in large-scale backend systems.

A feature flag platform is a compact way to practice them all.

## 1.2 End Goal

By the end of this project the student will have built a production-ready feature flag platform:

```text
Management Plane
      |
      v
Configuration Database
      |
      v
Redis Cache
      |
      v
Pub/Sub
      |
      v
Evaluator Cluster
      |
      v
SDK
      |
      v
Application
```

Every box is deployable.

Every component is testable.

Every interaction is observable.

The final system should be strong enough to discuss in backend interviews at companies that care about distributed systems, production reliability, and platform engineering.

---

# Chapter 2

# Why Feature Flag Platforms Exist

Let us begin with a naive system.

```java
if (newFeatureEnabled) {
    showNewWifiSettings();
}
```

Suppose the feature contains a bug.

The application must now be redeployed.

Deployment might take:

- 10 minutes
- 20 minutes
- an hour
- longer if mobile clients are involved

This is unacceptable for high-scale systems.

Instead, the application asks a service:

```java
if (featureClient.evaluate("new-wifi-settings", userContext)) {
    showNewWifiSettings();
}
```

Now behavior is data instead of code.

That is one of the biggest shifts in modern software engineering.

## 2.1 Progressive Rollout

Imagine 10 million users.

Do we enable the feature for 10 million users immediately?

No.

We roll it out gradually:

```text
employees
   |
   v
1%
   |
   v
5%
   |
   v
10%
   |
   v
25%
   |
   v
50%
   |
   v
100%
```

Every major technology company uses this pattern.

The names differ:

- feature flags
- feature gates
- experiments
- remote configuration
- dynamic configuration
- kill switches

The central idea is the same:

production behavior should be controllable without redeploying software.

## 2.2 Kill Switches

A kill switch is a feature flag used for emergency shutdown.

For example:

```text
payment-v2-enabled = false
```

If the new payment system starts failing, an engineer disables the flag.

The application returns to the old path.

No redeploy.

No rebuild.

No waiting for an app store release.

This is one of the most practical examples of operational control.

## 2.3 Experimentation

Feature flags also power A/B tests.

One group sees version A.

Another group sees version B.

The system must assign users deterministically.

If user 42 gets version B today, user 42 should usually get version B tomorrow.

That requirement leads directly to hashing, bucketing, and stable identity.

## 2.4 Configuration Propagation

The hardest part is not storing a boolean.

The hard part is moving configuration safely through a distributed system.

When an engineer changes a flag,

- the database must commit the change
- caches must update
- evaluator nodes must learn the new value
- SDKs must receive or fetch the new configuration
- stale nodes must recover
- failures must not corrupt the rollout

This is why a simple product idea becomes a serious backend systems project.

---

# Chapter 3

# Requirements Engineering

Before designing a system, we must state what the system is supposed to do.

Requirements are not paperwork.

They are the boundary between vague ambition and engineering.

## 3.1 Functional Requirements

The platform must support:

- creating feature flags
- updating feature flags
- deleting or archiving feature flags
- enabling and disabling flags
- percentage-based rollouts
- user targeting rules
- environment separation
- audit history
- flag evaluation through an API
- flag evaluation through an SDK
- configuration propagation to evaluator nodes

Example environments:

- development
- staging
- production

Example targeting rules:

- enable for internal employees
- enable for users in the United States
- enable for iOS version greater than 18
- enable for 10% of users
- disable for a blocked account list

## 3.2 Non-Functional Requirements

The platform must be:

- low latency
- highly available
- horizontally scalable
- observable
- testable
- safe under concurrent updates
- resilient to cache failures
- resilient to message delivery failures

The evaluator path is the most latency-sensitive path.

Applications may call it on every request.

Therefore, the target should be:

```text
p50 evaluation latency: < 10 ms
p95 evaluation latency: < 30 ms
p99 evaluation latency: < 75 ms
```

These numbers are not universal.

They are design targets that force good architectural decisions.

## 3.3 Consistency Requirements

Feature flag systems rarely require strict global consistency.

If one server sees the new flag value 100 milliseconds before another server, that may be acceptable.

But the system must avoid dangerous inconsistency.

Examples:

- a disabled kill switch must propagate quickly
- invalid flag definitions must not be evaluated
- partially written rules must never be served
- concurrent edits must not silently overwrite each other

The system should provide eventual consistency for normal updates and stronger safety for administrative writes.

## 3.4 Availability Requirements

The evaluator should continue serving decisions even if:

- Redis is temporarily unavailable
- the database is unavailable
- pub/sub messages are delayed
- a management API instance crashes
- an evaluator pod restarts

The system should degrade gracefully.

For feature flags, stale configuration is usually better than no configuration.

For kill switches, stale configuration can be dangerous.

That tension is one of the central design problems.

---

# Chapter 4

# High Level Architecture

The system has two major planes.

## 4.1 Management Plane

The management plane is used by engineers and operators.

It handles:

- creating flags
- editing rules
- approving rollout changes
- recording audit events
- publishing configuration changes

It is optimized for correctness and traceability.

It does not need to serve millions of requests per second.

## 4.2 Evaluation Plane

The evaluation plane is used by applications.

It handles:

- loading flag configuration
- caching flag configuration
- evaluating user context against rules
- returning decisions quickly

It is optimized for latency and availability.

This separation is critical.

Administrative writes and runtime reads have different performance profiles.

They should not be forced through the same bottleneck.

## 4.3 Architecture Diagram

```text
                 +----------------------+
                 |  Web Admin Console   |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 |   Management API     |
                 |  Java + Spring Boot  |
                 +----------+-----------+
                            |
              +-------------+--------------+
              |                            |
              v                            v
     +------------------+          +------------------+
     | PostgreSQL       |          | Redis            |
     | Source of Truth  |          | Hot Config Cache |
     +------------------+          +--------+---------+
                                             |
                                             v
                                    +------------------+
                                    | Redis Pub/Sub    |
                                    | Change Events    |
                                    +--------+---------+
                                             |
                 +---------------------------+---------------------------+
                 |                           |                           |
                 v                           v                           v
        +----------------+          +----------------+          +----------------+
        | Evaluator Pod  |          | Evaluator Pod  |          | Evaluator Pod  |
        | Local Cache    |          | Local Cache    |          | Local Cache    |
        +-------+--------+          +-------+--------+          +-------+--------+
                |                           |                           |
                +---------------------------+---------------------------+
                                             |
                                             v
                                   +--------------------+
                                   | Application SDKs   |
                                   | Java Client First  |
                                   +--------------------+
```

## 4.4 Source of Truth

PostgreSQL is the source of truth.

Redis is not the source of truth.

Evaluator memory is not the source of truth.

The SDK is not the source of truth.

This distinction matters.

When the system recovers from failure, it must know which data store is authoritative.

## 4.5 Hot Path

The hot path is the path used during normal application execution.

For flag evaluation:

```text
Application
   |
   v
SDK
   |
   v
Evaluator
   |
   v
Local In-Memory Cache
```

The hot path should not depend on PostgreSQL.

Ideally, it should not depend on Redis for every request either.

The evaluator should keep a local in-memory copy of the current configuration.

---

# Chapter 5

# Component Design

## 5.1 Management API

The Management API is a Java Spring Boot service.

It exposes REST endpoints for administrative operations.

Example endpoints:

```text
POST   /api/projects
POST   /api/projects/{projectId}/environments
POST   /api/flags
GET    /api/flags/{flagKey}
PUT    /api/flags/{flagKey}
POST   /api/flags/{flagKey}/publish
GET    /api/flags/{flagKey}/audit-events
```

The Management API must validate every update before publishing it.

It should reject:

- missing flag keys
- duplicate rules
- invalid percentage values
- invalid environment references
- unsafe rule expressions
- stale version updates

## 5.2 Configuration Database

PostgreSQL stores durable configuration.

Core tables:

```text
projects
environments
flags
flag_versions
targeting_rules
rollout_rules
audit_events
```

The important design choice is versioning.

Flags should not simply be overwritten.

Every meaningful change should create a new version.

That gives the system:

- auditability
- rollback
- optimistic locking
- safer publishing

## 5.3 Redis Cache

Redis stores hot configuration snapshots.

Example key design:

```text
flags:{projectKey}:{environmentKey}:{flagKey}
flags:{projectKey}:{environmentKey}:all
```

Redis helps evaluator pods reload configuration quickly after startup.

It also reduces read pressure on PostgreSQL.

Redis should be treated as a performance layer, not a correctness layer.

## 5.4 Pub/Sub Bus

Redis Pub/Sub can broadcast configuration changes:

```json
{
  "eventType": "FLAG_PUBLISHED",
  "projectKey": "settings",
  "environmentKey": "production",
  "flagKey": "new-wifi-settings",
  "version": 12,
  "publishedAt": "2026-07-12T19:31:00Z"
}
```

Evaluator pods subscribe to these events.

When an event arrives, they reload the affected flag.

Redis Pub/Sub is simple and excellent for learning.

It is not durable.

That means evaluators must also have a recovery path.

## 5.5 Evaluator Service

The Evaluator Service answers runtime evaluation requests.

Example endpoint:

```text
POST /api/evaluate
```

Example request:

```json
{
  "projectKey": "settings",
  "environmentKey": "production",
  "flagKey": "new-wifi-settings",
  "user": {
    "id": "user-123",
    "country": "US",
    "email": "person@apple.com",
    "appVersion": "18.1"
  }
}
```

Example response:

```json
{
  "enabled": true,
  "variant": "treatment",
  "reason": "PERCENTAGE_ROLLOUT_MATCH",
  "flagVersion": 12
}
```

The evaluator should be stateless from a deployment perspective but stateful internally because it has a local cache.

This is common in backend systems.

The pod can be replaced at any time.

The local cache can be rebuilt.

## 5.6 SDK

The first SDK should be a Java SDK.

It should provide a simple API:

```java
boolean enabled = featureClient.isEnabled(
    "new-wifi-settings",
    UserContext.builder()
        .userId("user-123")
        .country("US")
        .email("person@apple.com")
        .build()
);
```

The SDK should handle:

- HTTP calls to the evaluator
- timeouts
- retries
- default values
- local fallback cache
- metrics hooks

An SDK turns a backend service into a developer platform.

That makes the project more realistic and more interview-worthy.

---

# Chapter 6

# Technology Selection

## 6.1 Java

Java is the core language for this project.

It directly supports the role requirements:

- object-oriented design
- JVM fundamentals
- concurrency
- testing
- backend service implementation
- enterprise-grade maintainability

Spring Boot is a practical choice for the first implementation.

It gives the student experience with a common Java web framework while leaving enough room to design the system carefully.

## 6.2 PostgreSQL

PostgreSQL is used for durable configuration.

It is excellent for:

- relational modeling
- transactions
- optimistic locking
- indexes
- audit history
- JSONB when limited flexibility is useful

Feature flag configuration has relational structure.

Projects contain environments.

Environments contain flags.

Flags contain versions.

Versions contain rules.

This is a natural fit for PostgreSQL.

## 6.3 Redis

Redis is used for:

- hot configuration cache
- pub/sub change propagation
- optional distributed rate limiting experiments

Redis introduces important distributed systems concepts:

- cache invalidation
- time-to-live
- stale reads
- reconnection
- best-effort messaging
- cache warmup

## 6.4 Kubernetes

Kubernetes is used to deploy:

- Management API pods
- Evaluator pods
- PostgreSQL or an external database connection
- Redis
- observability tools

The student should learn:

- Deployments
- Services
- ConfigMaps
- Secrets
- readiness probes
- liveness probes
- horizontal pod autoscaling
- rolling updates

## 6.5 AWS

AWS can be used for a production-style deployment:

- EKS for Kubernetes
- RDS for PostgreSQL
- ElastiCache for Redis
- CloudWatch for logs and metrics
- ECR for container images

Local development can use Docker Compose.

Cloud deployment should come after the system works locally.

## 6.6 Testing Stack

Recommended Java testing tools:

- JUnit 5
- Mockito
- Testcontainers
- WireMock
- Awaitility

Testing should not be an afterthought.

For this project, testing is part of the architecture.

---

# Chapter 7

# System Workflows

## 7.1 Create Flag

```text
Engineer
   |
   v
Admin Console
   |
   v
Management API
   |
   v
PostgreSQL
```

The create operation stores a draft flag.

It should not automatically publish to production.

Production changes should be deliberate.

## 7.2 Publish Flag

```text
Engineer
   |
   v
Management API
   |
   v
PostgreSQL Transaction
   |
   v
Redis Snapshot Update
   |
   v
Pub/Sub Event
   |
   v
Evaluator Cache Reload
```

The publish workflow is one of the most important workflows in the system.

It must be reliable and observable.

The Management API should:

1. validate the candidate flag version
2. write the published version to PostgreSQL
3. update Redis with the serialized snapshot
4. publish a change event
5. record an audit event

In a more advanced version, this should use the transactional outbox pattern.

## 7.3 Evaluate Flag

```text
Application
   |
   v
SDK
   |
   v
Evaluator Service
   |
   v
Local Cache
   |
   v
Evaluation Engine
   |
   v
Decision
```

The evaluator must apply rules in a deterministic order.

Example:

1. if the flag is globally disabled, return false
2. if the user is explicitly included, return true
3. if the user is explicitly excluded, return false
4. if a targeting rule matches, evaluate the rule result
5. if a percentage rollout matches, return true
6. otherwise return the default value

Order matters.

Without a clear order, different nodes may produce different decisions.

## 7.4 Roll Back Flag

Rollback should be a first-class workflow.

The system should allow an engineer to publish a previous known-good version.

Rollback should still create a new audit event.

The audit log should show:

- who performed the rollback
- when it happened
- which version became active
- why the rollback happened

---

# Chapter 8

# Data Flow

## 8.1 Write Path

The write path begins with an engineer changing configuration.

```text
Admin Console
   |
   v
Management API
   |
   v
Validation Layer
   |
   v
PostgreSQL
   |
   v
Redis
   |
   v
Pub/Sub
```

The write path prioritizes correctness.

It can tolerate slightly higher latency.

## 8.2 Read Path

The read path begins with an application evaluating a feature.

```text
Application
   |
   v
SDK
   |
   v
Evaluator
   |
   v
In-Memory Cache
```

The read path prioritizes latency and availability.

It should avoid database calls during normal evaluation.

## 8.3 Cache Refresh

Evaluator pods should refresh configuration in three ways:

1. startup load from Redis
2. pub/sub reload after change event
3. periodic reconciliation against Redis or PostgreSQL

The periodic reconciliation job protects against missed pub/sub messages.

This is an important production lesson:

best-effort event delivery should be paired with periodic repair.

## 8.4 Deterministic Bucketing

Percentage rollout requires deterministic hashing.

Example:

```text
hash(flagKey + ":" + userId) % 10000
```

If the result is less than the rollout threshold, the user is included.

For a 10% rollout:

```text
threshold = 1000
bucket range = 0..9999
included if bucket < 1000
```

Use 10,000 buckets instead of 100 for better precision.

The same user should receive the same decision across evaluator pods.

That means the algorithm must be deterministic and shared.

---

# Chapter 9

# Scalability Strategy

## 9.1 Scale Reads Separately From Writes

Feature flag systems are read-heavy.

One flag may be edited once per day but evaluated millions of times.

Therefore, scale the evaluator independently from the management API.

```text
Management API replicas: 2-3
Evaluator replicas:      many
```

## 9.2 Horizontal Scaling

Evaluator pods are horizontally scalable because each pod can maintain its own local cache.

Kubernetes can scale evaluator pods based on:

- CPU utilization
- request rate
- p95 latency
- custom metrics

## 9.3 Cache Locality

The fastest network call is the one you do not make.

Local memory is faster than Redis.

Redis is faster than PostgreSQL.

PostgreSQL is more durable than both.

The architecture uses each layer for its strength.

```text
Local memory: fastest runtime evaluation
Redis: shared hot cache and propagation layer
PostgreSQL: durable source of truth
```

## 9.4 Database Indexing

Indexes should support common lookup patterns:

```sql
CREATE UNIQUE INDEX idx_flags_env_key
ON flags(environment_id, flag_key);

CREATE INDEX idx_flag_versions_flag_id_version
ON flag_versions(flag_id, version_number);

CREATE INDEX idx_audit_events_flag_id_created_at
ON audit_events(flag_id, created_at DESC);
```

Indexes are part of system design.

They determine whether the system remains fast as data grows.

## 9.5 Multi-Region Considerations

A first version can run in one region.

An advanced version can support multiple regions.

Multi-region design introduces harder problems:

- cross-region replication
- conflict resolution
- regional failover
- data residency
- propagation latency

For this project, multi-region should be discussed in design and optionally implemented later.

---

# Chapter 10

# Failure Model

Distributed systems are defined by failure.

The design is incomplete until it explains what happens when components break.

## 10.1 PostgreSQL Failure

If PostgreSQL is unavailable:

- Management API writes should fail safely
- Evaluator pods should continue using local cache
- Redis may still serve the latest cached configuration
- audit writes cannot be accepted

The platform should not pretend a write succeeded if the source of truth did not commit it.

## 10.2 Redis Failure

If Redis is unavailable:

- Management API can still write to PostgreSQL
- publish propagation may be delayed
- evaluator pods continue serving from local memory
- reconciliation should repair state after Redis recovers

This is where the transactional outbox becomes useful.

Instead of relying on a direct Redis publish inside the request path, the system can store a durable event in PostgreSQL and let a background worker publish it later.

## 10.3 Pub/Sub Message Loss

Redis Pub/Sub does not guarantee durable delivery.

If an evaluator pod is disconnected, it may miss a change event.

The solution is periodic reconciliation.

Each evaluator should periodically compare its known version with the latest version in Redis or PostgreSQL.

## 10.4 Evaluator Pod Crash

If an evaluator pod crashes:

- Kubernetes restarts it
- readiness probe should fail until cache warmup completes
- startup should load configuration from Redis
- if Redis is unavailable, startup can optionally load from PostgreSQL

Readiness matters.

A pod should not receive traffic before it can evaluate flags correctly.

## 10.5 Bad Configuration

Bad configuration is a failure mode.

Examples:

- a rule targets the wrong country
- a percentage value is set to 100 instead of 10
- a kill switch is accidentally disabled
- a JSON rule is malformed

The system should reduce this risk through:

- validation
- previews
- dry runs
- approvals for production
- audit events
- rollback

## 10.6 Network Partitions

If evaluator pods cannot reach Redis or PostgreSQL, they should keep serving from local cache.

This creates stale reads.

Stale reads are acceptable for many flags.

They may not be acceptable for emergency kill switches.

An advanced design can mark certain flags as critical and require shorter TTLs, stronger refresh behavior, or direct fallback checks.

---

# Chapter 11

# Deployment Architecture

## 11.1 Local Development

Local development should use Docker Compose:

```text
management-api
evaluator-api
postgres
redis
```

This allows the student to run the entire system on a laptop.

## 11.2 Kubernetes Deployment

Kubernetes deployment should include:

- Deployment for Management API
- Deployment for Evaluator API
- Service for Management API
- Service for Evaluator API
- ConfigMap for non-secret configuration
- Secret for credentials
- readiness and liveness probes
- HorizontalPodAutoscaler for evaluator pods

Example readiness behavior:

```text
Evaluator pod starts
   |
   v
Loads config snapshot
   |
   v
Subscribes to pub/sub
   |
   v
Readiness probe passes
   |
   v
Receives traffic
```

## 11.3 AWS Deployment

Production-style AWS deployment:

```text
EKS          -> Java services
RDS          -> PostgreSQL
ElastiCache  -> Redis
ECR          -> Docker images
CloudWatch   -> logs and metrics
```

The goal is not to become an AWS specialist.

The goal is to understand how backend systems run in the real world.

## 11.4 Observability

The system should expose metrics:

- evaluation request count
- evaluation latency
- cache hit rate
- cache reload count
- pub/sub event count
- stale configuration age
- flag publish count
- failed publish count

It should produce structured logs:

```json
{
  "event": "flag_evaluated",
  "flagKey": "new-wifi-settings",
  "environment": "production",
  "result": true,
  "reason": "PERCENTAGE_ROLLOUT_MATCH",
  "latencyMs": 4
}
```

It should expose traces for important workflows:

- publish flag
- reload evaluator cache
- evaluate flag

Observability turns the project from a demo into an operational system.

---

# Chapter 12

# Project Roadmap

This project should be built in phases.

Do not attempt to build the final system on day one.

Engineering is decomposition.

## Phase 1

Build the domain model.

Deliverables:

- project entity
- environment entity
- flag entity
- flag version entity
- targeting rule entity
- rollout rule entity
- audit event entity

Learning goals:

- relational modeling
- JPA or JDBC persistence
- constraints
- indexes
- migrations

## Phase 2

Build the Management API.

Deliverables:

- create flag
- update draft flag
- publish flag
- rollback flag
- list audit events

Learning goals:

- REST API design
- validation
- optimistic locking
- service-layer design
- unit testing

## Phase 3

Build the Evaluation Engine.

Deliverables:

- rule evaluator
- percentage rollout evaluator
- deterministic hash bucketing
- reason codes
- default values

Learning goals:

- OOP design
- pure functions
- deterministic behavior
- edge case testing

## Phase 4

Add Redis Cache.

Deliverables:

- serialized flag snapshots
- cache write on publish
- cache read on evaluator startup
- cache miss fallback

Learning goals:

- Redis data modeling
- serialization
- stale cache handling
- resilience

## Phase 5

Add Pub/Sub Propagation.

Deliverables:

- publish change events
- evaluator subscription
- local cache reload
- periodic reconciliation

Learning goals:

- event-driven design
- eventual consistency
- missed message recovery
- concurrency

## Phase 6

Build the Java SDK.

Deliverables:

- client configuration
- evaluate API
- timeouts
- retries
- fallback defaults
- SDK-level tests

Learning goals:

- developer experience
- client libraries
- API ergonomics
- failure handling

## Phase 7

Containerize and Deploy.

Deliverables:

- Dockerfiles
- Docker Compose
- Kubernetes manifests
- readiness probes
- liveness probes
- AWS deployment notes

Learning goals:

- containerization
- Kubernetes basics
- service networking
- cloud deployment

## Phase 8

Add Observability.

Deliverables:

- metrics
- logs
- traces
- dashboards
- alert examples

Learning goals:

- production debugging
- SLO thinking
- latency analysis
- operational readiness

## Final Portfolio Story

At the end, the student should be able to say:

I built a production-style feature flag platform in Java and Spring Boot with PostgreSQL as the source of truth, Redis for hot configuration caching and pub/sub propagation, Kubernetes deployment, deterministic rollout evaluation, audit history, rollback support, and a Java SDK for application integration.

That story maps directly to the role:

- Java backend development
- cloud-based distributed systems
- REST APIs
- relational databases
- NoSQL/cache systems
- Kubernetes
- CI/CD readiness
- testable maintainable code
- networking and low-latency service design
- JVM and production operations awareness

This is not a toy project.

It is a backend systems project with a real architecture.

