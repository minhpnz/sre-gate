# Terminal refinement and API contract

## Terminal experience

The SRE opens the generated HTML report and uses a terminal to request changes. Keep the interface small; free text is the default. These commands illustrate the intended CLI, which is not implemented yet:

```text
$ sre-gate evaluate --repository <application-url> --ref <ref>
Evaluation: eval-123
SRE report v1 is ready: <artifact-location>
Qualification: BLOCKED | 2 blockers | 1 unknown
Enter feedback, or /approve to finalize this assessment.

SRE > Redis is the Celery result backend, not the message broker. Review the configuration and update the architecture.
Updated dependency roles, architecture edges, and affected failure modes.
Saved revision 2. Refresh the report to see the changes.

SRE > /approve
Approved revision 2. Qualification remains BLOCKED.
Developer and Manager reports are being generated.
```

The terminal waits locally. API/worker execution never waits on `input()`. A proposed `sre-gate review <evaluation-id>` reconnects to an existing draft.

| Input | Behavior |
| --- | --- |
| Free text | Refine the current assessment and relevant report sections |
| `/show` | Show a terminal summary and current HTML artifact location |
| `/diff` | Show the current revision's changes relative to its parent |
| `/undo` | Create a new draft revision restoring the preceding content |
| `/approve` | Approve the exact displayed revision and trigger downstream reports |
| `/exit` | Leave review; retain the last committed draft |
| `/help` | Explain these commands and how to resume |

Blank input is ignored. Unknown slash commands show help rather than becoming model instructions. Interrupt/EOF exits without approval. If a refinement is still running, show its operation ID; reconnecting checks its status before retrying. For noninteractive callers, evaluation returns IDs/status and never infers human approval from missing terminal input.

## Refinement behavior

Classify requests within one refinement service/agent; a separate AI router is unnecessary.

| Request | Action |
| --- | --- |
| Improve wording or reorganize explanation | Update structured narrative fields and rerender |
| Add owner/context supplied by SRE | Save attributed human-provided information |
| Challenge a technical finding | Inspect cited evidence and rerun the relevant reviewer/check |
| Correct a dependency role | Inspect configuration; update graph, inventory, related risks and coverage |
| Add a recommendation | Create an advisory item with provenance, without inventing a mandatory standard |
| Remove an AI false positive | Record rationale/evidence and human disposition, preserve audit history |
| Remove a deterministic failure | Re-evaluate or process an authorized exception; preserve original result |

Return a structured change proposal with base revision, changed fields/IDs, evidence, rationale, remaining unknowns, and affected sections. Validate it in application code, recompute the gate, commit a new revision, then render. Routine feedback applies without an extra confirmation for every edit; `/undo` supports recovery. Ask a focused clarification only when ambiguity would materially change the meaning.

Keep unrelated validated findings intact. Do not rerun all agents for an editorial change. Do not mutate application source or trust conversational history over persisted state.

## Approval rules

- Approval is a literal client command or an authenticated approval API request, never an LLM tool decision.
- Bind approval to `expected_revision` and the validated content hash. Reject if refinement is pending or the revision is stale.
- The authenticated principal supplies the reviewer identity; do not trust an `approved_by` field in user/model payloads.
- No per-finding checkbox ritual is required. Preserve unresolved issues and qualification exactly as reviewed.
- Freeze the approved snapshot and SRE artifact, then enqueue two report jobs using that approval ID.
- Later feedback creates a new draft. It requires another approval before new final audience reports can be generated.

## Proposed HTTP interface

All paths are a baseline contract. The backend is required; individual endpoint naming can evolve before clients are published.

| Method and path | Input / result |
| --- | --- |
| `POST /evaluations` | Repositories/refs, configuration, idempotency key → `202`, evaluation ID/status |
| `GET /evaluations/{id}` | Stage, qualification if available, current revision, coverage, operation/artifact links |
| `GET /evaluations/{id}/assessment` | Current assessment, optionally a requested immutable revision |
| `POST /evaluations/{id}/feedback` | Prompt, expected revision, idempotency key → `202`, refinement operation ID |
| `POST /evaluations/{id}/reevaluate` | Selected supported domains, reason, expected revision → `202`, operation ID |
| `POST /evaluations/{id}/undo` | Expected revision → new draft revision or operation ID |
| `POST /evaluations/{id}/approve` | Expected revision/hash and idempotency key → approval ID and generation status |
| `GET /evaluations/{id}/revisions` | Revision metadata and change summaries |
| `GET /operations/{id}` | Progress/result or structured failure |
| `GET /evaluations/{id}/reports/{audience}` | Authorized artifact/redirect; explicit revision or approval selector |

Use structured error codes for invalid inputs, authentication/authorization failure, not found, stale revision (`409`), unavailable/not-yet-generated artifacts, and transient infrastructure errors. Expose actionable retry information without secrets. Developer/Manager reports requested before approval are unavailable, not silently generated from a draft.

An approval retry with the same key returns the same approval. Submission retries return the original evaluation only if the request fingerprint matches; reuse of a key with different content is a conflict. Include ownership/access checks for all state and artifact reads, not just mutation endpoints.

## Concurrency and recovery

At most one mutation may commit against a given current revision. Use database transactions/version checks and stage leases so duplicate worker delivery cannot commit two conflicting refinements. Multiple users can read concurrently; a stale writer reloads the updated assessment.

Persist feedback before scheduling its operation and preserve its status across disconnects. A failed refinement retains the last valid revision. Reuse a model session opportunistically; recreate it from the current canonical snapshot, relevant evidence, and prior feedback when unavailable.
