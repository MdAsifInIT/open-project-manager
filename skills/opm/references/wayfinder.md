# Wayfinder

Resolve ambiguous or high-risk decisions before planning. Produces decisions, never code.

Destination: `.opm/SPEC.md`. Questions by status: `.opm/MAP.md`. Decision log: `.opm/ANSWERS.md`.

## Modes

- **Chart:** New problem space. Create `MAP.md` with `Fog` entries for known unknowns, then decompose into `Frontier` questions.
- **Resolve:** Take the next `Frontier` question, investigate (code, experiments, docs), record in `ANSWERS.md`, unblock dependents in `MAP.md`.
- **Refresh:** New findings or changed requirements. Re-check `Completed` decisions; downgrade invalid ones to `Frontier`.

## Statuses

- `Fog`: too vague to ask crisply. Decompose or defer with rationale.
- `Blocked`: depends on an open question; list its ID.
- `Frontier`: single testable decision, no open dependencies.
- `Completed`: has an `ANSWERS.md` entry.

IDs are permanent (`Q-001`, ...). `Blocked` → `Frontier` only when all blockers are `Completed`.

## Formats

`MAP.md`:
```markdown
### Q-001: Which storage engine for event history?
- **Status:** Frontier
- **Dependencies:** None
- **Context:** Sub-10ms reads for recent events, append-heavy writes.
```

`ANSWERS.md`:
```markdown
### Q-001: Which storage engine for event history?
- **Decision:** PostgreSQL with BRIN index on timestamp.
- **Rationale:** Spike confirmed sub-10ms reads; append-only fits BRIN.
- **Evidence:** Branch `spike/event-store-pg`, PR #42 benchmarks.
- **Consequences:** Needs pg 15+. Rules out DynamoDB here.
- **Revisit When:** Writes exceed 50k/s or reads become random-access.
```

## Done when

- Every `Fog` decomposed or deferred with rationale; every `Blocked` names its blocker.
- Every `Completed` has an `ANSWERS.md` entry; `SPEC.md` reflects decisions.
- No implementation code written.
