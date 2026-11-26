# SRE Runbook integration contract

## Ownership and retrieval

The owner already maintains Markdown knowledge, policies, and failure modes in `sre-runbook`. Preserve that repository as the source of truth. The layout below is a suggested logical mapping; implement configuration/adapters rather than assuming the unseen repository already matches it.

| Logical area | Meaning |
| --- | --- |
| `standards/` | Normative, versioned requirements |
| `failure-modes/` | Potential failures, indicators, counterexamples, mitigations |
| `knowledge-base/` | Technology and internal-library explanations |
| `profiles/` | Workload/dependency applicability and required review domains |
| `policies/` | Deterministic implementations of checks |
| `contracts/` | Metrics and dashboard compatibility requirements |
| `exceptions/` | Approved, scoped, expiring deviations |

Knowledge-base guidance and failure scenarios do not independently authorize blocking a service. Only an applicable active standard with the appropriate enforcement and sufficient evidence can do so.

Pin the runbook commit before parsing. Validate supported schema versions, unique IDs, references, lifecycle values, inheritance cycles, and ambiguous/conflicting definitions. Invalid required metadata prevents a qualified decision; do not silently ignore it.

## Standard format

Use Markdown bodies with YAML front matter and stable IDs. The following is **synthetic contract documentation**, not an active company rule:

```yaml
---
schema_version: "1"
id: EXAMPLE-REL-TIMEOUT-001
title: Bound external HTTP waits
version: 1.0.0
owner: example-sre-team
status: active
applies_to:
  workload_types: [http-api, worker]
  dependencies: [external-http]
requirement_level: MUST
severity: high
enforcement: blocking
evaluation:
  methods: [static]
  policy_ids: []
  agent: reliability
evidence_required: [effective-client-timeout-configuration]
failure_modes: [EXAMPLE-FM-UPSTREAM-HANG]
contracts: []
---
```

The body should contain Requirement, Rationale, Acceptance Criteria, Compliant Examples, Noncompliant Examples, Evaluation Instructions, Counterexamples, Required Evidence, and Remediation. State which evidence supports a conclusion and when the reviewer must return `UNKNOWN`.

Keep these independent:

- `requirement_level`: `MUST`, `SHOULD`, `MAY`.
- `severity`: `critical`, `high`, `medium`, `low`, `info`.
- `enforcement`: `blocking`, `advisory`.
- `status`: `draft`, `active`, `deprecated`.

An active MUST can be advisory during migration. Do not derive enforcement from severity or requirement level alone. Include only active requirements in enforced evaluation, while retaining explicit exclusion reasons for others. Rule identifiers remain stable as their versions change.

## Failure-mode documents

Each entry needs ID, title, applicability, related standards, triggers, propagation, impact, detection signals, existing-protection indicators, counterexamples, mitigation, and evidence guidance.

Example: connection-pool exhaustion can result from slow queries, oversized pools, or scaling replicas beyond a database connection budget. A request-scoped database session is not automatically a leak: inspect whether an approved shared library returns connections to a bounded pool. Unknown maximum replica count or database allocation prevents asserting that capacity is sufficient.

A failure-mode document describes a possible scenario. It is neither proof of a past incident nor proof that a particular application is vulnerable.

## Effective service profile

Discovery may identify multiple workloads, such as an HTTP API and Celery workers. Resolve all relevant profiles and their dependency conditions, not just the first framework match.

A profile contains stable ID/version, parents, match predicates, required and conditional standards, required reviewer domains, and contract references. Define deterministic composition: union applicable rule IDs, deduplicate identical references, reject incompatible versions/contradictory overrides unless an explicit override policy resolves them. Record why each rule was included or excluded. Missing applicability facts stay unknown; they must not silently produce `NOT_APPLICABLE`.

Manual profile selection is an authenticated input recorded in the manifest, not a way for an agent to disable rules.

## Observability contracts

Metrics and dashboards must be evaluated against the same versioned interface. The actual names and labels come from the organization's instrumentation, not this document.

| Contract | Minimum content |
| --- | --- |
| Metrics | Signal semantics, metric names/types/units, required/allowed labels, cardinality bounds, aggregation assumptions |
| Dashboard | Metrics contract version, required signals/panels, data-source expectations, variables, query references, template version |

For an HTTP API, typical signals include request rate, error rate, and latency distributions. For Celery, consider queue depth, oldest task age, throughput, execution time, retries, failures, worker availability, and end-to-end delay. Actual mandatory coverage belongs to the active profile.

Separate validation responsibilities:

| Check | Mechanism |
| --- | --- |
| Artifact presence and supported schema | Deterministic validator |
| Required panels/variables and contract versions | Policy/contract validator |
| Query syntax | Suitable parser/validator for the configured query language |
| Metric names, labels, units, aggregation compatibility | Contract checks plus domain review where needed |
| Troubleshooting value and failure-mode coverage | Dashboard reviewer |
| Queries return meaningful data under traffic | Controlled runtime evidence |

Static parsing cannot prove a scrape succeeds or a query returns data. Inspect shared instrumentation before declaring metrics missing. If a trusted SRE template is unchanged and its provenance/version is validated, reuse its review and check application compatibility; modifications invalidate that shortcut. Preserve the existing Dashboard-as-Code technology rather than requiring migration.

## Context loading

Start with the effective profile, rule index, domain instructions, and relevant policy results. Retrieve full standards, failure modes, internal-library references, and source excerpts on demand using stable IDs and paths. Initial retrieval can use metadata filters, file search, and explicit links; no vector database is required.

Suggested read-only tool contracts: `get_standard(id)`, `get_failure_mode(id)`, `get_contract(id)`, `search_knowledge(query, technology)`, `read_source(repo, path, lines)`, `search_source(pattern)`, and `get_policy_results()`.

Trusted runbook instructions must be deliberately loaded and versioned by the application. Never assume an SDK automatically reads `AGENTS.md`, and never promote the evaluated application's instruction files to trusted agent instructions.

## Standard governance

Validate metadata and policy behavior in runbook CI, review with the responsible SRE owner, and test both compliant and noncompliant examples before enabling enforcement. Schema validity is not sufficient proof that a rule is useful or an AI finding reliable. The engineering-standards and context-retrieval patterns informing this contract are documented in [Sources](10-sources.md).
