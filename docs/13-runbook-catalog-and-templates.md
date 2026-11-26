# Illustrative runbook catalog and authoring templates

The conversation proposed the following **40 candidate standards**. They were missing from the initial brief. They are preserved for authoring and fixture design, not activated as company policy. All enforcement labels below are historical proposals requiring SRE owner review. Real requirements belong in the external runbook.

## Candidate catalog from the conversation

| Historical ID | Candidate requirement | Proposed enforcement |
| --- | --- | --- |
| SRE-OBS-001 | Required metrics for the workload profile | Blocking |
| SRE-OBS-002 | Prometheus scrape configuration | Blocking |
| SRE-OBS-003 | Bounded metric cardinality | Blocking |
| SRE-OBS-004 | Structured logging | Blocking |
| SRE-OBS-005 | Request/task correlation ID | Profile-dependent |
| SRE-OBS-006 | Sensitive information absent from logs | Blocking |
| SRE-OBS-007 | Dashboard contract compatibility | Blocking |
| SRE-OBS-008 | Actionable alerting | Blocking |
| SRE-OBS-009 | Distributed tracing | Advisory or tier-dependent |
| SRE-REL-001 | External dependency timeout | Blocking |
| SRE-REL-002 | Bounded retry strategy | Blocking |
| SRE-REL-003 | Exponential backoff and jitter | Profile-dependent |
| SRE-REL-004 | Idempotency for retryable side effects | Profile-dependent |
| SRE-REL-005 | Graceful shutdown | Blocking |
| SRE-REL-006 | Bounded concurrency | Profile-dependent |
| SRE-REL-007 | Dependency failure handling | Blocking |
| SRE-REL-008 | Avoid blocking I/O in asynchronous execution | Advisory |
| SRE-K8S-001 | CPU/memory resource requests | Blocking |
| SRE-K8S-002 | Resource limits appropriate to workload policy | Profile-dependent |
| SRE-K8S-003 | Readiness probe | Profile-dependent |
| SRE-K8S-004 | Appropriate liveness/startup probes | Profile-dependent |
| SRE-K8S-005 | Graceful termination configuration | Blocking |
| SRE-K8S-006 | Deployment rollback strategy | Blocking |
| SRE-K8S-007 | Pod disruption budget | Availability-dependent |
| SRE-K8S-008 | Autoscaling strategy | Workload-dependent |
| SRE-DB-001 | Bounded database connection pool | Blocking |
| SRE-DB-002 | Database query/connection timeout | Blocking |
| SRE-DB-003 | Backup and recovery strategy | Blocking when the service owns data |
| SRE-DB-004 | Safe database migration | Blocking |
| SRE-MQ-001 | Message-processing idempotency | Delivery-semantics-dependent |
| SRE-MQ-002 | Retry and poison-message handling | Blocking |
| SRE-MQ-003 | Queue-depth or consumer-lag monitoring | Blocking |
| SRE-MQ-004 | Safe acknowledgement/offset commit | Blocking |
| SRE-OPS-001 | Service-owner identification | Blocking |
| SRE-OPS-002 | Service-dependency inventory | Blocking |
| SRE-OPS-003 | Incident escalation procedure | Blocking |
| SRE-OPS-004 | Troubleshooting runbook | Blocking |
| SRE-OPS-005 | Deployment and rollback documentation | Blocking |
| SRE-OPS-006 | SLI/SLO definition | Tier-dependent |
| SRE-OPS-007 | Capacity planning | Tier-dependent |

### Identifier caution

The conversation used multiple illustrative naming schemes: `SRE-OBS-MET-001` and `SRE-OBS-001` for metrics, and several timeout IDs. Some later mockup IDs conflict with the catalog: `SRE-OBS-009` labels a queue-age recommendation in one report but distributed tracing here; `SRE-K8S-004` labels memory limits in another example but probes here. Do not merge these into an authoritative registry. Resolve actual IDs from the real runbook. New synthetic fixtures use `EXAMPLE-` IDs and explicit references.

## Complete metrics-standard example

Illustrative content for an external runbook document; the nested code blocks describe a template, not a file to automatically install as policy:

````markdown
---
schema_version: "1"
id: EXAMPLE-OBS-HTTP-001
title: HTTP request instrumentation
version: 1.0.0
owner: example-sre-team
status: draft
applies_to:
  workload_types: [http-api]
requirement_level: MUST
severity: high
enforcement: advisory
evaluation:
  methods: [static, runtime]
  policy_ids: []
  agent: metrics
evidence_required:
  - instrumentation_configuration
  - scrape_configuration
  - runtime_metric_sample
failure_modes: []
contracts: [EXAMPLE-HTTP-RED-V1]
---

# HTTP request instrumentation

## Requirement

Expose request volume, distinguishable error outcomes, and request-duration
distributions according to the referenced metrics contract.

## Rationale

SRE needs to detect traffic changes, error increases, and latency regressions.

## Acceptance criteria

- Count requests and distinguish errors.
- Provide a latency distribution suitable for the required percentile views.
- Use bounded label values and the contract's names, types, and units.
- Demonstrate collection and changing observations under controlled traffic.

## Noncompliant pattern

```python
request_count.labels(user_id=user.id).inc()
```

## Candidate compliant pattern

```python
request_count.labels(method="GET", route="/users/{id}", status="200").inc()
```

This illustrates bounded labels; it is not proof of complete instrumentation.

## Evaluation instructions and counterexamples

Inspect startup, middleware, shared libraries, and deployment configuration.
A missing literal metrics route does not prove missing instrumentation.
Validate the effective library behavior and do not infer scrape success from code.

## Required evidence and unknowns

Record each acceptance criterion separately. If a required runtime sample is
unavailable, retain UNKNOWN for that criterion. Explain how to obtain it.

## Remediation

Use the approved instrumentation and align the application, scrape configuration,
and dashboard with the same contract version.
````

This example starts `draft/advisory` deliberately. Activating it and enabling blocking enforcement are separate SRE governance decisions.

## Failure-mode template

```yaml
id: EXAMPLE-FM-POOL-001
title: Database connection pool exhaustion
severity: high
applies_to:
  dependencies: [postgresql]
related_standards: [EXAMPLE-DB-POOL-001]
detection:
  methods: [static_analysis, runtime_metrics, load_testing]
```

| Body section | Example content |
| --- | --- |
| Scenario | Consumers occupy the available pool/database connections; new work cannot acquire one. |
| Triggers | Slow queries, unreleased connections, larger replica count, excessive per-process pools. |
| Propagation | Waiting acquisitions consume request/task capacity; delays and timeouts affect callers. |
| Impact | Degraded API requests and delayed background work; specific business effects require application evidence. |
| Detection | Pool utilization, acquisition wait, database connection count, request/task timeout rate. |
| Static indicators | Unbounded pools, missing acquisition timeout, unbalanced acquire/release, replica budget absent. |
| Counterexamples | Request-scoped sessions backed by a bounded shared pool and reliably released are not leaks. |
| Existing protections | Record only observed configuration, library guarantees, or test evidence. |
| Mitigation | Bound pool/acquisition waits; size aggregate connections against the allocation; test saturation. |
| Unknowns | Maximum processes/replicas, other database clients, allocation, runtime behavior. |

`EXAMPLE-DB-POOL-001` is a placeholder for a corresponding synthetic standard; this snippet is not a complete runnable rule pack.

## Profile inheritance example

```yaml
id: example-fastapi
version: 1.0.0
extends: [example-base]
match:
  framework: fastapi
  workload_type: http-api
required_standards:
  - EXAMPLE-OBS-HTTP-001
  - EXAMPLE-LOG-001
  - EXAMPLE-REL-TIMEOUT-001
  - EXAMPLE-REL-SHUTDOWN-001
conditional_standards:
  - when:
      dependency: postgresql
    include: [EXAMPLE-DB-POOL-001, EXAMPLE-DB-TIMEOUT-001]
required_agents: [metrics, logging, reliability, dashboard]
contracts:
  metrics: EXAMPLE-HTTP-RED-V1
  dashboard: EXAMPLE-FASTAPI-OVERVIEW-V1
```

This fragment references placeholder parent/rule definitions that must exist in a complete fixture. `example-base` supplies common ownership, logging, deployment, and runbook expectations. A Celery profile adds task/queue signals; a Kafka-consumer profile adds lag, throughput, rebalance, offset/acknowledgement, and delivery-semantics review. PostgreSQL, Redis, Kafka, and external APIs add dependency-specific conditions. A mixed API/worker service composes applicable profiles rather than choosing one exclusively.

## Linked observability-contract examples

```yaml
id: EXAMPLE-HTTP-RED-V1
version: 1.0.0
signals:
  request_rate:
    metric: http_requests_total
    type: counter
    required_labels: [method, route, status]
  error_rate:
    metric: http_requests_total
    type: counter
    error_selector:
      status: "5.."
  request_duration:
    metric: http_request_duration_seconds
    type: histogram
    unit: seconds
    required_labels: [method, route]
forbidden_labels: [user_id, request_id, session_id, raw_url]
```

```yaml
id: EXAMPLE-FASTAPI-OVERVIEW-V1
version: 1.0.0
requires:
  metrics_contract: EXAMPLE-HTTP-RED-V1
required_panels:
  - {signal: request_rate, panel_type: timeseries}
  - {signal: error_rate, panel_type: timeseries}
  - {signal: latency_p95, panel_type: timeseries}
  - {signal: latency_p99, panel_type: timeseries}
required_variables: [namespace, service]
validation:
  validate_promql: true
  validate_metric_references: true
  validate_label_references: true
```

The error selector is an illustrative regex, not a complete PromQL expression. Percentiles are derived from the configured duration distribution, not necessarily separate metric names. Define the histogram representation, aggregation, bucket assumptions, and label provenance when implementing. Namespace/service labels might be added by collection infrastructure; verify that rather than assuming they come from application code. Adapt all names to the actual internal library.

## Runbook maintenance contract

Author/edit standard → validate metadata/unique IDs/references → run policy tests and agent regression cases → responsible SRE owner review → publish version → enable advisory use → promote selected requirements to blocking after migration and validation. Record applicable policy, contract, and runbook versions in every evaluation.

A normal standard-content update should take effect in the next evaluation without rewriting reviewer prompts or releasing the engine. New schema capabilities or executable checker types may still require an engine change. Keep the current run's pinned inputs unchanged.
