# Focused proof questions

Use the rows that apply to changed behavior.

| Changed mechanism | Question and useful proof |
| --- | --- |
| Schemas and generated contracts | Do producer, exported schema, generated client, and consumer agree on the changed semantics? Trace affected variants and meaningful edge values such as omitted, null, false, or zero. Generic parse success cannot prove a changed discriminator or field mapping. |
| Authorization, privacy, identifiers | Can a reachable input cross a tenant, entitlement, consent, or validation boundary? Trace enforcement through the real entry point. Check delimiter collisions, external URLs, and unauthenticated behavior where implicated. Redaction checks need relevant captured records, including structured fields and rendered text, under the repository's policy. |
| Persistence, retries, concurrency | What persists after success, rejection, conflicting writes, cancellation, or partial failure? Check transaction cleanup, idempotency identity, and the losing writer's outcome. For migration changes, inspect compatibility and stable historical semantics rather than importing mutable runtime policy into migration history. |
| Queues, caches, realtime | Who owns recovery and invalidation? Follow stale, unavailable, terminal, and missed-event states where changed. Check executable bounds on retries, polling, leases, and cleanup, and prove that the affected consumer eventually observes the required state. |
| Errors and observability | Does a failure preserve the required state and produce the intended typed error or diagnostic? Inspect broad catches and best-effort writes for swallowed failures. Logs and metrics must prove the specific outcome without exposing restricted data or introducing unbounded labels. |
| User interaction | Does the actual user action reach the required visible and persisted outcome? Inspect region-specific assertions, navigation and session state, and relevant browser evidence. Global text matches or arbitrary first-element selectors may pass for the wrong reason. |
| Performance and resource use | Is the workload representative of the claim, and are baseline and changed measurements comparable? Require the input, environment, denominator, and repeatability appropriate to the claim. Component savings do not establish whole-job or production capacity gains. |
