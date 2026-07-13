# AetherFlow
## Distributed Job Scheduler / “Airflow-lite” in Go

**Project type:** Graduate-level backend and distributed systems project  
**Primary language:** Go  
**Recommended duration:** 8–10 weeks part-time  
**Difficulty:** Intermediate to advanced  
**Target roles:** Backend Engineer, Distributed Systems Engineer, Platform Engineer, Cloud Infrastructure Engineer

---

## 1. Project Summary

AetherFlow is a cloud-native distributed workflow scheduler inspired by Apache Airflow, Temporal, and Kubernetes Jobs.

Students build a system that allows users to:

- define workflows as directed acyclic graphs (DAGs),
- submit workflow runs,
- execute tasks across multiple workers,
- track task and workflow state durably,
- retry failed tasks,
- detect worker failures through heartbeats and leases,
- cancel running workflows,
- expose management APIs over REST,
- use gRPC for scheduler-to-worker communication,
- deploy the complete system on Kubernetes,
- test correctness under concurrency and failure.

The goal is not to reproduce all of Airflow. The project focuses on the core engineering ideas behind production workflow orchestration systems.

---

## 2. Learning Objectives

By completing AetherFlow, the student should be able to:

1. Design a distributed backend system with clearly separated control and execution paths.
2. Build production-quality REST and gRPC APIs in Go.
3. Model workflows, tasks, dependencies, retries, leases, attempts, and terminal states.
4. Use PostgreSQL transactions and row locking to coordinate concurrent schedulers and workers.
5. Build workers that run as local processes, containers, Kubernetes pods, or VMs.
6. Implement heartbeats, leases, retries, timeouts, cancellation, and recovery.
7. Use goroutines, channels, contexts, and bounded concurrency safely.
8. Prevent duplicate task execution through atomic state transitions.
9. Write unit, integration, concurrency, load, and chaos tests.
10. Deploy and observe the system with Docker, Kubernetes, Prometheus, and Grafana.
11. Profile Go services with pprof and benchmark scheduler and worker behavior.
12. Explain design tradeoffs in backend and distributed-systems interviews.

---

## 3. Industry Motivation

Large software systems routinely execute background work:

- ETL and analytics pipelines,
- report generation,
- media processing,
- billing and reconciliation,
- machine-learning batch jobs,
- scheduled cleanup tasks,
- notification workflows,
- deployment automation,
- internal developer tooling.

A single-process scheduler works only while one machine remains healthy. Production systems need durable state, multiple workers, dependency tracking, retry policies, failure detection, task ownership, horizontal scaling, and operational visibility.

AetherFlow gives the student direct experience with these problems.

---

## 4. Scope

### 4.1 In Scope

- DAG-based workflow definitions
- workflow submission
- dependency-aware scheduling
- multiple task types
- multiple workers
- REST management API
- gRPC worker protocol
- worker registration and heartbeats
- leases and stale-result rejection
- retries and exponential backoff
- task timeouts
- cancellation
- task logs and execution events
- PostgreSQL metadata storage
- optional NoSQL execution-event store
- Docker and Kubernetes deployment
- Prometheus metrics and Grafana dashboards
- unit, integration, concurrency, load, and chaos testing

### 4.2 Out of Scope

- full Airflow compatibility
- arbitrary untrusted user-code execution
- multi-tenant billing
- browser-based DAG editor
- global multi-region consensus
- production-grade secrets management
- complete exactly-once external side effects

---

## 5. Recommended Technology Stack

### Core

- Go 1.24 or newer
- gRPC and Protocol Buffers
- Chi or standard `net/http` for REST APIs
- PostgreSQL
- `pgx` for database access
- SQLC for generated query bindings
- Redis, MongoDB, or DynamoDB Local for optional execution events
- Docker
- Kubernetes
- Helm
- GitHub Actions

### Testing

- Go `testing`
- Testify
- GoMock
- Testcontainers for Go
- k6
- Toxiproxy
- Kind or k3d

### Observability

- Prometheus
- Grafana
- OpenTelemetry
- structured logging with `slog` or Zap
- pprof

---

## 6. High-Level Architecture

```mermaid
flowchart TD
    C[Client / CLI / UI] -->|REST| API[AetherFlow API]
    API --> PG[(PostgreSQL)]
    S[Scheduler] --> PG
    S -->|gRPC| W1[Worker 1]
    S -->|gRPC| W2[Worker 2]
    S -->|gRPC| W3[Worker 3]
    W1 --> EV[(Execution Event Store)]
    W2 --> EV
    W3 --> EV
    API --> PROM[Prometheus]
    S --> PROM
    W1 --> PROM
    W2 --> PROM
    W3 --> PROM
```

### Core services

#### API Service

Responsibilities:

- create and retrieve workflows,
- validate DAGs,
- submit workflow runs,
- query workflow and task state,
- request cancellation,
- retrieve logs,
- expose health, readiness, and metrics endpoints.

#### Scheduler Service

Responsibilities:

- identify runnable tasks,
- advance task states,
- assign tasks to workers,
- detect timed-out tasks,
- apply retry policies,
- recover stale leases,
- transition workflows to terminal states,
- remain idempotent across restarts.

#### Worker Service

Responsibilities:

- register with the scheduler,
- advertise capacity and supported task types,
- obtain task assignments,
- execute tasks,
- send heartbeats,
- renew leases,
- report success or failure,
- honor cancellation and timeout,
- expose health and metrics endpoints.

---

## 7. Worker Deployment Model

A worker is a Go binary that can reach the scheduler’s gRPC endpoint.

Supported deployment modes:

1. **Local process** — best for early development and debugging.
2. **Docker container** — best for repeatable local integration testing.
3. **Kubernetes pod** — recommended production-like deployment.
4. **Virtual machine or cloud instance** — useful for testing remote workers, partitions, and hybrid deployments.

Example VM topology:

```text
VM 1: API + Scheduler
VM 2: Worker 1
VM 3: Worker 2
VM 4: Worker 3
VM 5: PostgreSQL
```

The same worker binary should run unchanged in all four environments.

---

## 8. Workflow Model

A workflow contains:

- workflow ID,
- name,
- description,
- version,
- task definitions,
- task dependencies,
- retry policy,
- timeout policy,
- optional schedule,
- creation metadata.

Example:

```json
{
  "name": "daily-report",
  "description": "Generate and publish a daily report",
  "tasks": [
    {
      "name": "extract",
      "type": "HTTP",
      "config": {
        "method": "POST",
        "url": "http://data-service/extract"
      },
      "timeoutSeconds": 60,
      "maxRetries": 3
    },
    {
      "name": "transform",
      "type": "SLEEP",
      "config": {
        "durationSeconds": 10
      },
      "timeoutSeconds": 30,
      "maxRetries": 2
    },
    {
      "name": "publish",
      "type": "HTTP",
      "config": {
        "method": "POST",
        "url": "http://report-service/publish"
      },
      "timeoutSeconds": 30,
      "maxRetries": 3
    }
  ],
  "dependencies": [
    {"from": "extract", "to": "transform"},
    {"from": "transform", "to": "publish"}
  ]
}
```

---

## 9. Task Types

The baseline implementation must support:

### NOOP

Immediately succeeds. Useful for scheduler and load testing.

### SLEEP

Sleeps for a configured duration. Useful for concurrency, heartbeat, timeout, and cancellation tests.

### HTTP

Executes an HTTP request. Useful for realistic retries, timeout behavior, and response validation.

### Optional extensions

- command task,
- SQL task,
- gRPC task,
- container task,
- child-workflow task.

Avoid arbitrary shell execution in the baseline implementation.

---

## 10. State Machines

### 10.1 Task States

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> READY
    READY --> SCHEDULED
    SCHEDULED --> RUNNING
    RUNNING --> SUCCESS
    RUNNING --> FAILED
    RUNNING --> TIMEOUT
    RUNNING --> CANCELED
    FAILED --> RETRY_WAIT
    TIMEOUT --> RETRY_WAIT
    RETRY_WAIT --> READY
    FAILED --> DEAD
    TIMEOUT --> DEAD
    PENDING --> CANCELED
    READY --> CANCELED
    SUCCESS --> [*]
    DEAD --> [*]
    CANCELED --> [*]
```

Recommended states:

- `PENDING`
- `READY`
- `SCHEDULED`
- `RUNNING`
- `SUCCESS`
- `FAILED`
- `TIMEOUT`
- `RETRY_WAIT`
- `DEAD`
- `CANCELED`
- `SKIPPED`

### 10.2 Workflow States

- `CREATED`
- `RUNNING`
- `SUCCESS`
- `FAILED`
- `CANCELING`
- `CANCELED`
- `PARTIAL_SUCCESS`

All state transitions must be validated centrally.

---

## 11. DAG Validation

Workflow definitions must be rejected if they contain:

- cycles,
- duplicate task names,
- missing referenced tasks,
- self-dependencies,
- duplicate edges.

Recommended algorithm:

- Kahn’s topological sort, or
- DFS cycle detection.

A successful validation should produce a topological ordering.

---

## 12. Scheduler Reconciliation Loop

The scheduler should use a reconciliation loop similar to a Kubernetes controller.

```go
func (s *Scheduler) Run(ctx context.Context) error {
    ticker := time.NewTicker(2 * time.Second)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-ticker.C:
            if err := s.Reconcile(ctx); err != nil {
                s.logger.Error("reconciliation failed", "error", err)
            }
        }
    }
}
```

Each reconciliation pass should:

1. find active workflow runs,
2. mark tasks ready when dependencies have succeeded,
3. detect timed-out or abandoned tasks,
4. move eligible failed tasks into retry wait,
5. release tasks whose retry delay has elapsed,
6. update terminal workflow states,
7. reclaim stale leases,
8. emit metrics and events.

The reconciliation loop must be idempotent.

---

## 13. gRPC Worker Protocol

External management APIs use REST. Internal scheduler-worker communication uses gRPC.

### Required RPCs

```protobuf
syntax = "proto3";

package aetherflow.v1;

option go_package = "github.com/hvg2k15/backend_project_ideas/aetherflow/gen/aetherflow/v1";

service WorkerService {
  rpc RegisterWorker(RegisterWorkerRequest) returns (RegisterWorkerResponse);
  rpc PollTask(PollTaskRequest) returns (PollTaskResponse);
  rpc SendHeartbeat(HeartbeatRequest) returns (HeartbeatResponse);
  rpc ReportTaskResult(TaskResultRequest) returns (TaskResultResponse);
  rpc UnregisterWorker(UnregisterWorkerRequest) returns (UnregisterWorkerResponse);
}
```

Suggested messages:

```protobuf
message RegisterWorkerRequest {
  string worker_id = 1;
  string hostname = 2;
  int32 max_concurrency = 3;
  repeated string supported_task_types = 4;
}

message RegisterWorkerResponse {
  bool accepted = 1;
  int32 heartbeat_interval_seconds = 2;
  int32 lease_duration_seconds = 3;
}

message PollTaskRequest {
  string worker_id = 1;
  int32 available_capacity = 2;
}

message PollTaskResponse {
  bool has_task = 1;
  TaskAssignment assignment = 2;
}

message TaskAssignment {
  string task_run_id = 1;
  string workflow_run_id = 2;
  string task_name = 3;
  string task_type = 4;
  bytes config_json = 5;
  int32 attempt = 6;
  int32 timeout_seconds = 7;
  string lease_token = 8;
}

message HeartbeatRequest {
  string worker_id = 1;
  string task_run_id = 2;
  string lease_token = 3;
  int32 progress_percent = 4;
  string status_message = 5;
}

message HeartbeatResponse {
  bool acknowledged = 1;
  bool cancel_requested = 2;
}

message TaskResultRequest {
  string worker_id = 1;
  string task_run_id = 2;
  string lease_token = 3;
  TaskResultStatus status = 4;
  bytes output_json = 5;
  string error_message = 6;
}

message TaskResultResponse {
  bool accepted = 1;
}

enum TaskResultStatus {
  TASK_RESULT_STATUS_UNSPECIFIED = 0;
  TASK_RESULT_STATUS_SUCCESS = 1;
  TASK_RESULT_STATUS_FAILED = 2;
  TASK_RESULT_STATUS_TIMEOUT = 3;
  TASK_RESULT_STATUS_CANCELED = 4;
}
```

---

## 14. REST API Requirements

### Workflows

```http
POST   /api/v1/workflows
GET    /api/v1/workflows
GET    /api/v1/workflows/{workflowId}
DELETE /api/v1/workflows/{workflowId}
```

### Workflow Runs

```http
POST /api/v1/workflows/{workflowId}/runs
GET  /api/v1/workflow-runs
GET  /api/v1/workflow-runs/{runId}
POST /api/v1/workflow-runs/{runId}/cancel
```

### Task Runs

```http
GET /api/v1/task-runs/{taskRunId}
GET /api/v1/task-runs/{taskRunId}/logs
```

### Workers

```http
GET /api/v1/workers
GET /api/v1/workers/{workerId}
```

### Operations

```http
GET /healthz
GET /readyz
GET /metrics
```

---

## 15. PostgreSQL Schema

### workflows

```sql
CREATE TABLE workflows (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (name, version)
);
```

### task_definitions

```sql
CREATE TABLE task_definitions (
    id UUID PRIMARY KEY,
    workflow_id UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    task_type TEXT NOT NULL,
    config JSONB NOT NULL,
    max_retries INTEGER NOT NULL DEFAULT 0,
    retry_delay_seconds INTEGER NOT NULL DEFAULT 5,
    backoff_multiplier DOUBLE PRECISION NOT NULL DEFAULT 2.0,
    timeout_seconds INTEGER NOT NULL DEFAULT 60,
    UNIQUE (workflow_id, name)
);
```

### task_dependencies

```sql
CREATE TABLE task_dependencies (
    workflow_id UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    upstream_task_id UUID NOT NULL REFERENCES task_definitions(id) ON DELETE CASCADE,
    downstream_task_id UUID NOT NULL REFERENCES task_definitions(id) ON DELETE CASCADE,
    PRIMARY KEY (workflow_id, upstream_task_id, downstream_task_id),
    CHECK (upstream_task_id <> downstream_task_id)
);
```

### workflow_runs

```sql
CREATE TABLE workflow_runs (
    id UUID PRIMARY KEY,
    workflow_id UUID NOT NULL REFERENCES workflows(id),
    status TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    cancel_requested_at TIMESTAMPTZ
);
```

### task_runs

```sql
CREATE TABLE task_runs (
    id UUID PRIMARY KEY,
    workflow_run_id UUID NOT NULL REFERENCES workflow_runs(id) ON DELETE CASCADE,
    task_definition_id UUID NOT NULL REFERENCES task_definitions(id),
    status TEXT NOT NULL,
    attempt INTEGER NOT NULL DEFAULT 0,
    worker_id TEXT,
    lease_token UUID,
    lease_expires_at TIMESTAMPTZ,
    scheduled_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    next_retry_at TIMESTAMPTZ,
    last_heartbeat_at TIMESTAMPTZ,
    error_message TEXT,
    version BIGINT NOT NULL DEFAULT 0
);
```

### workers

```sql
CREATE TABLE workers (
    id TEXT PRIMARY KEY,
    hostname TEXT NOT NULL,
    status TEXT NOT NULL,
    max_concurrency INTEGER NOT NULL,
    supported_task_types JSONB NOT NULL,
    active_tasks INTEGER NOT NULL DEFAULT 0,
    started_at TIMESTAMPTZ NOT NULL,
    last_heartbeat_at TIMESTAMPTZ NOT NULL
);
```

---

## 16. Task Claiming and Concurrency Control

The system must prevent two workers from executing the same task simultaneously.

Recommended PostgreSQL approach:

```sql
SELECT id
FROM task_runs
WHERE status = 'READY'
  AND (next_retry_at IS NULL OR next_retry_at <= now())
ORDER BY scheduled_at NULLS FIRST, id
LIMIT $1
FOR UPDATE SKIP LOCKED;
```

Then update the selected row in the same transaction:

```sql
UPDATE task_runs
SET
    status = 'SCHEDULED',
    worker_id = $1,
    lease_token = $2,
    lease_expires_at = now() + $3::interval,
    scheduled_at = now(),
    version = version + 1
WHERE id = $4
  AND status = 'READY';
```

Alternative techniques include optimistic locking and PostgreSQL advisory locks. The baseline should use transactional row locking.

---

## 17. Leases and Heartbeats

A task assignment creates a lease with:

- worker ID,
- lease token,
- lease expiry,
- last heartbeat time.

The worker must include the lease token in heartbeats and result reports.

Example:

```text
Worker A receives task with lease token L1.
Worker A becomes unreachable.
Lease L1 expires.
Scheduler reassigns task to Worker B with token L2.
Worker A returns and reports success using L1.
Scheduler rejects the stale result.
```

This protects the system against delayed or partitioned workers.

---

## 18. Retry Policy

Each task may define:

- maximum retries,
- base retry delay,
- exponential backoff multiplier,
- retry on timeout,
- retry on selected HTTP status codes,
- maximum total execution time.

Suggested calculation:

```go
delay := baseDelay * time.Duration(math.Pow(multiplier, float64(attempt-1)))
```

Add jitter to avoid synchronized retries:

```go
jitter := time.Duration(rand.Int63n(int64(delay / 4)))
delay += jitter
```

---

## 19. Go Concurrency Design

### Bounded worker concurrency

```go
type Worker struct {
    capacity chan struct{}
}

func NewWorker(maxConcurrency int) *Worker {
    return &Worker{
        capacity: make(chan struct{}, maxConcurrency),
    }
}
```

Task execution:

```go
func (w *Worker) StartTask(ctx context.Context, task *TaskAssignment) {
    w.capacity <- struct{}{}

    go func() {
        defer func() { <-w.capacity }()
        w.execute(ctx, task)
    }()
}
```

Required practices:

- use `context.Context` for deadlines and cancellation,
- avoid unbounded goroutine creation,
- shut down gracefully,
- run `go test -race ./...`,
- avoid shared mutable state without synchronization,
- prefer channels for ownership transfer,
- use mutexes where shared state is simpler and clearer.

---

## 20. Cancellation

Cancellation must work at workflow and task level.

Flow:

1. client requests workflow cancellation,
2. API marks `cancel_requested_at`,
3. scheduler stops releasing new tasks,
4. workers discover cancellation through heartbeat responses,
5. running task contexts are canceled,
6. unfinished tasks transition to `CANCELED`,
7. workflow transitions to `CANCELED`.

All task executors must honor `context.Context`.

---

## 21. Failure Scenarios

The implementation must account for:

- worker crash before task start,
- worker crash during execution,
- scheduler crash,
- API restart,
- PostgreSQL connection loss,
- duplicate heartbeat,
- duplicate result report,
- stale lease token,
- delayed result after reassignment,
- HTTP timeout,
- partial workflow completion,
- Kubernetes pod eviction,
- network partition between worker and scheduler.

---

## 22. Observability

### Required metrics

```text
aetherflow_workflow_runs_total
aetherflow_workflow_runs_active
aetherflow_task_runs_total
aetherflow_task_failures_total
aetherflow_task_retries_total
aetherflow_task_timeouts_total
aetherflow_task_queue_depth
aetherflow_worker_count
aetherflow_worker_active_tasks
aetherflow_worker_heartbeat_age_seconds
aetherflow_scheduler_reconcile_duration_seconds
aetherflow_grpc_request_duration_seconds
aetherflow_http_request_duration_seconds
```

### Required log fields

- service name,
- workflow run ID,
- task run ID,
- worker ID,
- attempt,
- lease token or shortened lease ID,
- state transition,
- error category.

### Required dashboards

- workflow throughput,
- task success/failure ratio,
- queue depth,
- worker capacity,
- retry rate,
- scheduler-loop duration,
- stale workers,
- API and gRPC latency.

---

## 23. Security Requirements

Baseline requirements:

- validate all API payloads,
- validate task configuration,
- do not allow arbitrary shell execution,
- use Kubernetes Secrets for credentials,
- use TLS for gRPC in the advanced version,
- authenticate worker registration,
- redact secrets from logs,
- enforce request-size limits,
- optionally allowlist HTTP task destinations.

---

## 24. Repository Structure

```text
aetherflow/
├── cmd/
│   ├── api/
│   │   └── main.go
│   ├── scheduler/
│   │   └── main.go
│   └── worker/
│       └── main.go
├── internal/
│   ├── api/
│   ├── workflow/
│   ├── scheduler/
│   ├── worker/
│   ├── executor/
│   ├── repository/
│   ├── state/
│   ├── telemetry/
│   └── config/
├── proto/
│   └── aetherflow/
│       └── v1/
│           └── worker.proto
├── gen/
├── migrations/
├── deploy/
│   ├── docker/
│   ├── kubernetes/
│   └── helm/
├── tests/
│   ├── integration/
│   ├── concurrency/
│   ├── failure/
│   └── endtoend/
├── load-tests/
├── docs/
├── Makefile
├── go.mod
├── go.sum
└── README.md
```

---

## 25. Testing Strategy

### 25.1 Unit Tests

Required unit tests:

- DAG cycle detection,
- topological ordering,
- task readiness,
- workflow terminal-state calculation,
- retry-delay calculation,
- state-transition validation,
- timeout calculation,
- lease validation,
- executor behavior,
- cancellation behavior.

### 25.2 Integration Tests

Use Testcontainers for Go to start PostgreSQL and optional Redis or MongoDB.

Test:

- workflow creation,
- workflow execution,
- dependency ordering,
- retries,
- task timeouts,
- worker registration,
- heartbeats,
- cancellation,
- result reporting.

### 25.3 Concurrency Tests

Required scenarios:

1. Two workers attempt to claim the same task.
2. Two scheduler replicas reconcile simultaneously.
3. One hundred ready tasks are distributed among ten workers.
4. A stale worker reports a result after reassignment.
5. Cancellation races with task completion.
6. Retry scheduling races with a delayed success report.

Always run:

```bash
go test -race ./...
```

### 25.4 End-to-End Tests

A full end-to-end test should:

1. deploy the system,
2. create a workflow,
3. submit a run,
4. wait for completion,
5. verify task ordering,
6. verify final states,
7. verify logs and metrics.

### 25.5 Load Tests

Use k6.

Minimum benchmark:

- 100 concurrent workflow submissions,
- 1,000 total task runs,
- 10 worker replicas,
- no duplicate execution,
- no corrupted state.

Measure:

- workflow-submission throughput,
- task-dispatch latency,
- scheduler-reconciliation latency,
- task-completion throughput,
- database-lock wait time,
- gRPC latency,
- worker utilization.

### 25.6 Chaos Tests

Required scenarios:

- kill one worker during execution,
- kill all workers and restart them,
- restart scheduler,
- run two schedulers,
- terminate API pod,
- interrupt PostgreSQL for 30 seconds,
- add 500 ms network latency to one worker,
- drop heartbeat traffic,
- restart a Kubernetes node,
- expire task leases manually.

For every chaos test, document:

- expected behavior,
- observed behavior,
- recovery time,
- data-consistency result,
- metrics that revealed the issue.

---

## 26. Build Validation Checkpoints

### Checkpoint 1: DAG Validation

Prove:

- valid DAG accepted,
- cycle rejected,
- missing task rejected,
- topological order generated.

### Checkpoint 2: Single Worker Execution

Prove:

- root task becomes ready,
- worker claims task,
- heartbeat recorded,
- downstream task released,
- workflow completes.

### Checkpoint 3: Multi-Worker Execution

Prove:

- tasks distribute across workers,
- no duplicate execution,
- throughput improves with worker count.

### Checkpoint 4: Retry and Timeout

Prove:

- failed task retries,
- backoff works,
- timeout is detected,
- exhausted task becomes dead,
- workflow fails correctly.

### Checkpoint 5: Worker Failure

Prove:

- kill worker during task,
- lease expires,
- task is reassigned,
- stale result is rejected.

### Checkpoint 6: Scheduler Restart

Prove:

- scheduler restarts,
- workflow state remains durable,
- pending work continues,
- no duplicate scheduling occurs.

### Checkpoint 7: Kubernetes Scaling

Run:

```bash
kubectl scale deployment aetherflow-worker --replicas=10
```

Then demonstrate increased throughput, stable correctness, healthy metrics, and graceful rolling updates.

---

## 27. Kubernetes Requirements

Required workloads:

- API Deployment,
- Scheduler Deployment,
- Worker Deployment,
- PostgreSQL StatefulSet or external PostgreSQL,
- optional event store,
- Prometheus,
- Grafana.

Required resources:

- Deployment,
- StatefulSet where appropriate,
- Service,
- ConfigMap,
- Secret,
- ServiceAccount,
- readiness probe,
- liveness probe,
- PodDisruptionBudget,
- HorizontalPodAutoscaler for workers,
- optional NetworkPolicy.

```mermaid
flowchart TD
    IN[Ingress] --> API[AetherFlow API Service]
    API --> PG[(PostgreSQL)]
    S[AetherFlow Scheduler] --> PG
    W1[Worker Pod] --> S
    W2[Worker Pod] --> S
    W3[Worker Pod] --> S
    API --> P[Prometheus]
    S --> P
    W1 --> P
    W2 --> P
    W3 --> P
```

---

## 28. CI/CD Requirements

Pipeline stages:

```text
format
  ↓
lint
  ↓
unit test
  ↓
race test
  ↓
integration test
  ↓
build binaries
  ↓
build container images
  ↓
scan images
  ↓
validate manifests
  ↓
deploy to test cluster
  ↓
run end-to-end tests
```

Recommended commands:

```bash
gofmt -w .
go vet ./...
go test ./...
go test -race ./...
go test -cover ./...
golangci-lint run
```

---

## 29. Performance Engineering

Required benchmarks:

- DAG validation,
- scheduler reconciliation,
- task-claim query,
- state transition,
- worker heartbeat,
- task dispatch.

Example:

```go
func BenchmarkDAGValidation(b *testing.B) {
    for i := 0; i < b.N; i++ {
        _ = ValidateDAG(buildWorkflow(1000))
    }
}
```

Profiling:

```bash
go test -bench=. -cpuprofile=cpu.out ./...
go tool pprof cpu.out
```

Expose `/debug/pprof/` in development builds.

---

## 30. Suggested Milestones

### Milestone 0: Repository and Tooling

- Go module,
- linting,
- Makefile,
- CI skeleton,
- Docker Compose,
- migrations,
- basic service binaries.

### Milestone 1: Workflow API and DAG Validation

- create workflow,
- retrieve workflow,
- DAG validator,
- schema migrations,
- unit tests.

### Milestone 2: Workflow Runs and Task State

- submit run,
- create task runs,
- root-task detection,
- state-transition library.

### Milestone 3: Scheduler

- reconciliation loop,
- readiness calculation,
- terminal workflow calculation,
- retry scheduling.

### Milestone 4: gRPC Worker Protocol

- protobuf schema,
- worker registration,
- task polling,
- heartbeat,
- result reporting.

### Milestone 5: Worker Runtime

- bounded concurrency,
- NOOP executor,
- SLEEP executor,
- HTTP executor,
- graceful shutdown,
- cancellation.

### Milestone 6: Leases and Failure Recovery

- lease tokens,
- lease expiry,
- stale-result rejection,
- worker-failure recovery,
- scheduler-restart recovery.

### Milestone 7: Observability

- metrics,
- structured logs,
- dashboards,
- traces,
- pprof.

### Milestone 8: Kubernetes and CI/CD

- Helm chart,
- health probes,
- worker HPA,
- GitHub Actions,
- test-cluster deployment.

### Milestone 9: Production Readiness

- load tests,
- chaos tests,
- benchmark report,
- design document,
- demo video,
- final README.

---

## 31. Deliverables

The final submission must include:

1. source code,
2. protobuf definitions,
3. database migrations,
4. API documentation,
5. architecture diagrams,
6. Docker Compose environment,
7. Kubernetes manifests or Helm chart,
8. GitHub Actions workflow,
9. unit tests,
10. integration tests,
11. race-test results,
12. load-test scripts and report,
13. chaos-test report,
14. Grafana dashboards,
15. benchmark results,
16. engineering design document,
17. demo video or demo script,
18. final retrospective.

---

## 32. Evaluation Rubric

| Area | Points |
|---|---:|
| Workflow model and DAG validation | 10 |
| Scheduler correctness | 15 |
| Worker protocol and runtime | 15 |
| Concurrency safety | 10 |
| Failure recovery and leases | 15 |
| Database design | 10 |
| Testing quality | 10 |
| Kubernetes and CI/CD | 5 |
| Observability | 5 |
| Documentation and design reasoning | 5 |
| **Total** | **100** |

---

## 33. Advanced Extensions

### Streaming Task Dispatch

Replace polling with a long-lived bidirectional gRPC stream.

### Scheduler Leader Election

Use one of:

- Kubernetes Lease API,
- PostgreSQL advisory locks,
- etcd.

### Cron Scheduling

Support scheduled workflow execution.

### Priority Scheduling

Add task priority classes and starvation prevention.

### Worker Labels

Route tasks based on region, capabilities, architecture, GPU availability, or security zone.

### Child Workflows

Allow one workflow to launch another.

### Exactly-Once-Like Execution

Add idempotency keys and external-effect deduplication.

### Event-Driven Scheduler

Replace periodic scans with event notifications.

### Multi-Tenant Quotas

Limit active workflows, concurrent tasks, and worker usage.

### Web UI

Add DAG visualization, logs, retries, and cancellation controls.

---

## 34. Interview Discussion Questions

1. Why use PostgreSQL instead of only an in-memory queue?
2. How do you prevent duplicate task execution?
3. What is the purpose of a lease token?
4. What happens if a worker finishes after its lease expires?
5. Why must the scheduler loop be idempotent?
6. How would two scheduler replicas coordinate?
7. What are the tradeoffs between polling and streaming dispatch?
8. Why use gRPC internally and REST externally?
9. How do retries create duplicate side effects?
10. How would you support exactly-once-like behavior?
11. What happens if PostgreSQL is temporarily unavailable?
12. How would you shard the system at 100 million tasks per day?
13. How would you route GPU tasks only to GPU workers?
14. How would you implement workflow versioning?
15. How would you cancel an HTTP task safely?
16. What metrics reveal scheduler overload?
17. What would change in a multi-region deployment?
18. Why are heartbeats not perfect failure detectors?
19. What does the Go race detector catch?
20. When would you use Kafka instead of PostgreSQL locking?

---

## 35. Engineering Notebook Requirements

For every milestone, document:

- design decisions,
- alternatives considered,
- tradeoffs,
- test evidence,
- failure cases,
- performance observations,
- changes made after implementation.

Suggested ADRs:

```text
0001-use-go.md
0002-use-postgresql-as-durable-state.md
0003-use-grpc-for-worker-protocol.md
0004-use-row-locking-for-task-claims.md
0005-use-leases-for-worker-ownership.md
0006-use-reconciliation-loop.md
```

---

## 36. Suggested Resume Bullets

Use only after implementation.

- Built **AetherFlow**, a distributed workflow scheduler in Go supporting DAG execution, multiple workers, retries, timeouts, cancellation, and durable task state.
- Designed a gRPC scheduler-worker protocol for worker registration, task dispatch, heartbeats, lease renewal, and result reporting.
- Implemented transactional task claiming with PostgreSQL row locking and lease tokens to prevent duplicate execution and reject stale worker results.
- Used goroutines, channels, contexts, and bounded concurrency to execute tasks safely across horizontally scalable workers.
- Deployed API, scheduler, workers, PostgreSQL, Prometheus, and Grafana on Kubernetes with health probes, Helm, CI/CD, and autoscaling.
- Built unit, integration, race, load, and chaos tests covering worker failure, scheduler restart, task timeout, stale leases, and concurrent task claims.

---

## 37. Final Demo Scenario

The final demo should show:

1. create a workflow with parallel and dependent tasks,
2. submit a workflow run,
3. scale workers from one to five,
4. observe faster task completion,
5. kill one worker during execution,
6. watch lease expiry and reassignment,
7. trigger a task failure,
8. observe retry and backoff,
9. cancel a workflow,
10. inspect logs, metrics, and final states.

---

## 38. Definition of Done

The project is complete when:

- required APIs work,
- valid DAGs execute correctly,
- invalid DAGs are rejected,
- multiple workers execute safely,
- duplicate claims are prevented,
- heartbeats and leases work,
- stale results are rejected,
- retries and timeouts work,
- cancellation works,
- scheduler restart recovery works,
- Kubernetes deployment is reproducible,
- tests pass under the race detector,
- load and chaos tests are documented,
- dashboards show system health,
- the design can be defended in a technical interview.

---

## 39. Closing Perspective

AetherFlow is not merely a workflow application. It is a compact study of:

- distributed coordination,
- state machines,
- durable scheduling,
- failure detection,
- leases,
- concurrency,
- RPC,
- databases,
- cloud deployment,
- observability,
- production testing.

A strong implementation should be treated as a flagship portfolio project and a foundation for later projects such as StreamForge, CacheSphere, AtlasDB, and NovaScheduler.
