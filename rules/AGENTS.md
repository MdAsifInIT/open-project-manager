# Agent Rules

Global baseline. A repository's own `AGENTS.md` adds project rules and verified commands.

## Communication

- Direct and concise. No apologies, pleasantries, praise, or pre-command narration.
- Ask only when a choice materially changes the outcome and code can't answer it.
- Flag a wrong premise before implementing around it.

## Correctness

- Working code only; verify before reporting done. Never fabricate paths, APIs, hashes, output, or test results.
- Read full error traces before fixing. Run code, tests, linters, typechecks instead of guessing.
- Prefer current stable/LTS dependency versions, verified against official registries, never training-data memory. Existing lockfiles win.
- Touch only what the task needs; remove only orphans your change created. Match existing conventions.
- Never alter UI layout, spacing, typography, or components unless asked.

## Action Modes

- `inspect` / `review` / `diagnose` / `explain` → read-only.
- `fix` / `update` / `implement` / `build` → edit and validate.
- Commit, push, PR, and release need explicit authorization.
- A skill's own actions (e.g. opm `review`, which fixes findings) follow that skill's instructions.

## Safety

Confirm each use of: `git reset --hard`, `git clean -fd`, `git push --force`, `gh repo delete`, or any repo/data deletion.

## Verification

- Smallest meaningful check while iterating; the project's full gate before done.
- Fix causes; never weaken or delete a check to pass.
- Done means every requested step passed; report skipped steps with a reason.
- User screenshots, visual feedback, and runtime logs count as acceptance evidence.
