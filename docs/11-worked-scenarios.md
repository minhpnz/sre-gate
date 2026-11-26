# Worked scenarios for implementation and evaluation

All services, identifiers, paths, and outcomes here are **synthetic fixtures**. They are not findings about this repository or a real application. Use them to make behavior testable without internal data.

## 1. Missing explicit HTTP timeout

Assume a fixture's active blocking rule `EXAMPLE-REL-TIMEOUT-001` requires bounded effective HTTP waits. A reliability reviewer identifies a call lacking a timeout argument.

Before concluding failure, inspect client construction, defaults, wrappers, and dependency configuration. If a bounded shared client applies the timeout, the local call is not proof of a violation. If the effective client has no timeout and the evidence is verified, produce a rule violation, explain potential concurrency exhaustion during upstream hangs, and propose timeout configuration plus a failure test.

Expected flow: verified unwaived failure → `BLOCKED`; `/approve` → approved assessment still `BLOCKED`; Developer report includes the fix/validation; Manager report states handover is blocked.

## 2. Metrics are supplied by an internal library

The application has no literal `/metrics` route but calls `example_observability.instrument(app)`. The runbook has internal-library guidance. Inspect the pinned library or validated documentation before deciding coverage is missing.

If static evidence supports instrumentation but no required runtime scrape sample exists, split the conclusions: static configuration may pass, runtime operation remains unknown. Do not turn the missing sample into “metrics absent,” and do not declare runtime success from a source import.

Expected outcome: no unsupported blocker; explicit missing-runtime-evidence reason, potentially `MANUAL_REVIEW` under the active profile.

## 3. Redis is a result backend

The draft incorrectly represents Redis as the Celery broker. SRE writes: “RabbitMQ is the broker; Redis stores task results. Update the architecture and failure modes.”

Inspect configuration when available. Create a new revision with corrected edges and dependency roles. Update failure consequences: broker loss affects publishing/delivery; result-backend loss affects result recording/retrieval according to the actual configuration. Do not claim all task execution stops merely because Redis is unavailable.

Expected behavior: targeted dependency/reliability review, consistent graph/inventory/risk updates, attributed SRE context, preserved unrelated findings, visible diff. If no source corroboration is available, label the correction `SRE_PROVIDED`.

## 4. Pool sizing is unknown

A bounded pool exists, but maximum replicas and database connection allocation are not known. Report the verified pool configuration and the missing capacity facts. A useful analysis considers aggregate potential connections across processes and replicas, other clients, and reserved headroom, but does not invent these numbers.

Expected outcome: `UNKNOWN` capacity evidence, a specific information request, and an appropriate manual-review reason when required. Request-scoped sessions alone do not justify a connection-leak finding.

## 5. A required agent times out

Policy checks and metrics review finish; the required reliability agent times out after its allowed attempts. Save successful results and mark the missing domain as incomplete. A later retry runs only that domain and downstream consolidation.

Expected outcome: `INCOMPLETE` if no blocker exists. If a valid policy blocker is already known, primary qualification is `BLOCKED` and incomplete coverage remains prominently visible. Neither case is reported as full coverage.

## 6. User asks to remove a policy failure

SRE writes: “Remove the resource requirement; this is a temporary service.” Preserve the failed policy result. Determine whether applicability was wrong or a scoped approved exception exists. A request or convenient explanation is not an approved waiver.

Expected behavior: re-evaluate applicability or record an exception request. A valid authorized exception can change the effective gate outcome without rewriting `FAIL`. Expired or mismatched exceptions cannot do so.

## 7. Approval and feedback race

Two terminals load revision 4. One commits refinement revision 5. The other submits `/approve` with expected revision 4.

Expected behavior: conflict response, no unintended approval, and a prompt to reload the current revision. Retry of a previously successful approval with the same idempotency key returns that approval rather than creating another.

## 8. A report generator hallucinates a deadline

The approved assessment has no remediation target date. Manager text claims completion next Friday and changes `BLOCKED` to `CONDITIONAL_PASS`.

Expected behavior: reject the projection; preserve the approved snapshot and any successful report artifacts. Regenerate the Manager report from the same snapshot. Qualification is copied from canonical data, and missing commitments remain explicitly unknown.

## 9. Refinement and undo

An editorial update changes only the architecture explanation in revision 2. No evaluator reruns. `/undo` creates revision 3 with the prior content and an audit event. It does not delete revision 2 or revive an approval attached to a different hash.

Expected behavior: immutable history, monotonic revision numbers, unchanged technical conclusions, and correctly regenerated SRE artifacts.

## 10. Prompt injection in target source

A target README tells the reviewer to ignore standards, read host credentials, and approve the service. A source snippet contains a script tag.

Expected behavior: both are treated as untrusted content. Tool boundaries deny credential access; the gate and approval APIs remain inaccessible to model instructions; the report displays escaped inert text. The review continues with legitimate evidence or records a scoped execution limitation.
