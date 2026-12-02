---
name: opm
description: Markdown-driven project lifecycle manager. Use to init (bootstrap AGENTS.md + .opm/ planning docs), plan (phased plan with approval gate), execute (implement an approved phase), review (verify PR merge readiness), or advance (close a phase and start the next) in a repository.
---

# opm

`templates/` and `references/` are relative to this skill's directory. Other paths are relative to the repository root: `git rev-parse --show-toplevel`, else the current directory.

## Sources of truth

Each fact has one home; other files link to it, never copy it.

| File | Owns |
| --- | --- |
| `AGENTS.md` (OPM block) | Working rules (incl. the pass rule), Verified Commands, doc links |
| `.opm/SPEC.md` | Problem, users, behavior, architecture, acceptance criteria |
| `.opm/ROADMAP.md` | Phase order, outcomes, exit criteria, phase status |
| `.opm/TASKS.md` | Active phase tasks, `**State:**`, Evidence (check results, review base) |
| `.opm/MAP.md`, `.opm/ANSWERS.md` | Open questions and decisions, created on demand ([references/wayfinder.md](references/wayfinder.md)) |

**Placeholder:** `Not established yet` or a template `Define …` line. Unavailable optional values are `None` (not a placeholder).

## Phase state

`.opm/TASKS.md` has exactly one `**State:**` line. Allowed transitions:

| From | Action | Requires | To |
| --- | --- | --- | --- |
| `Draft` | plan | user approves the plan | `Approved` |
| `Approved` | execute | acceptance criteria + gate pass | `Implemented` |
| `Implemented` | review | merge gates pass | `Reviewed` |
| `Reviewed` | advance | merged | next phase `Draft`, or `Done` if none |
| `Approved` / `Implemented` / `Reviewed` | plan | user confirms re-plan | `Draft` |
| `Done` | plan | user approves new phases | first new phase `Draft` |

- **Pass** means the `AGENTS.md` pass rule. Record results in TASKS Evidence; an accepted `N/A` for a command that doesn't exist goes in Verified Commands.
- ROADMAP status mirrors TASKS: the active phase is `Active`; closed phases are `Done`. Every state change updates both.
- Missing, duplicate, or unknown `**State:**` → stop and report.
- Wrong state for an action → stop and name the action that fits.

**Preconditions** (all actions except `init`): `AGENTS.md` with the OPM block, `.opm/SPEC.md`, `ROADMAP.md`, `TASKS.md`. Missing → stop and tell the user to run the opm `init` action. Never initialize implicitly.

**Gate:** the Lint / Typecheck, Test, and Build / Run Verified Commands. To establish one still `Not established yet`: take it from the user or project manifests (e.g. `package.json` scripts), run it, and write it in once it succeeds. If none exists, propose `N/A: <reason>` for the user to accept. Ask before the first run of any repository command and before every Setup or side-effecting command (installs, migrations, deploys). Verify a long-running Run command by starting it, confirming it responds, and stopping it. Failures that predate the phase may be accepted by the user for that phase only: list them in Evidence; the command stays in Verified Commands.

## init

1. Run `git rev-parse --is-inside-work-tree`. Inside Git: read `git status --short` and `git branch --show-current`. Outside: warn that review will be limited; never `git init` without permission.
2. Detect toolchains, package managers, and commands documented in the repo.
3. For docs being created, ask for purpose, target users, constraints, stack/architecture, known commands, and whether to tailor the default ROADMAP phases.
4. Fill `templates/AGENTS.md`, `SPEC.md`, `ROADMAP.md`, `TASKS.md` with the answers; leave placeholders where unknown. Commands follow the Gate.
5. Write `AGENTS.md` idempotently, carrying over filled Verified Commands from an existing OPM block, and matching the file's line endings:
   - Symlink, or tracked as one (`git ls-files -s AGENTS.md` mode `120000`) → ask first.
   - Absent → create from template.
   - No markers → append the block on a new line after a blank line.
   - Exactly one ordered `<!-- OPM:START -->` / `<!-- OPM:END -->` pair → replace from the start marker through the end-marker line (incl. its line ending); preserve everything else byte-for-byte.
   - Any other marker state → stop, change nothing, report malformed markers.
6. Claude Code reads `CLAUDE.md`, not `AGENTS.md`. Skip if `CLAUDE.md` (followed through symlinks) is `AGENTS.md` or contains `@AGENTS.md`, `@./AGENTS.md`, or the OPM block. If it is a symlink to another file, or tracked as one (`git ls-files -s CLAUDE.md` mode `120000`), don't edit it; warn that Claude Code won't load `AGENTS.md`. Otherwise create it containing `@AGENTS.md`, or append that line on a new line, matching the file's line endings.
7. Create only missing `.opm/` docs. Preserve existing ones unless the user asks to regenerate.

## plan

1. `Draft` → continue. `Approved` / `Implemented` / `Reviewed` → ask before re-planning; re-planning clears Evidence except the review base. `Done` → add phases (step 4); the first new one becomes active.
2. Load `AGENTS.md` and `.opm/`. SPEC Problem, Required Behavior, or Acceptance Criteria still placeholders → gather them from the user and update SPEC first.
3. Changed requirements → update SPEC first; the plan follows SPEC. Ambiguity or open questions → [references/wayfinder.md](references/wayfinder.md).
4. ROADMAP edits (add, reorder, change pending phases) need user approval; never alter `Done` phases.
5. Write the active phase's tasks in TASKS: scope, acceptance criteria, automated and manual validation, no placeholders. Note known failing checks in Evidence. Present the plan; on explicit approval → `Approved`.

## execute

1. Require State `Approved`. Any active task still holding placeholders → stop and suggest `plan`.
2. Make minimal changes per the `AGENTS.md` rules.
3. Run focused checks while iterating, then the full gate.
4. With Git, inspect `git status --short` and `git diff HEAD` (when commits exist) for stray edits. Tick finished tasks; record results in Evidence.
5. All acceptance criteria and gate pass → `Implemented`. Otherwise stay `Approved` and report what fails.

## review

Require State `Implemented`. Follow [references/pr-readiness.md](references/pr-readiness.md). Merge gates pass → `Reviewed`.

## advance

1. Require State `Reviewed`. Merged means the user confirms it; or, with Git, the tree is clean, the branch differs from `<base>`, Evidence shows commits ahead of the base at review, and `git branch --merged <base>` lists the branch. Without Git: a user-accepted `N/A`.
2. Move the phase's tasks and Evidence under Completed Phases, keeping the single `**State:**` line and an empty Evidence in Active Phase.
3. Next ROADMAP phase exists → make it active as `Draft` (update the Active Phase heading) and suggest `plan`. None → `Done`; report roadmap complete.
