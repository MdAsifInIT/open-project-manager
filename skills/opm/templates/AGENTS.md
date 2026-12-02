<!-- OPM:START -->
## Open Project Manager

Rules outside this block take precedence over it.

### Rules

1. **Dependencies:** Manifests and lockfiles are authoritative. New dependencies use compatible stable/LTS versions verified against the official registry; no unrelated upgrades.
2. **Minimal change:** Only what the task requires. No unsolicited refactors.
3. **Maintainability:** Follow existing conventions and structure. Clarity over cleverness.
4. **UI integrity:** Never alter layout, spacing, typography, or components unless instructed.
5. **Pass rule:** A check passes only if it ran and succeeded, or is `N/A: <reason>` the user explicitly accepted. Never weaken a check, report an unrun check as passed, or fabricate hashes, output, or review status.
6. **Safety:** Ask before commit, push, opening or updating a PR, or release. Confirm each use of `git reset --hard`, `git clean -fd`, `git push --force`, `gh repo delete`, or any data deletion.

### Verified Commands

Each is a command that ran successfully here, `N/A: <reason>` the user accepted, or `Not established yet`.

- **Setup:** Not established yet.
- **Lint / Typecheck:** Not established yet.
- **Test:** Not established yet.
- **Build / Run:** Not established yet.

### Docs

- **What & why** (problem, users, architecture, acceptance): [`.opm/SPEC.md`](./.opm/SPEC.md)
- **Phases:** [`.opm/ROADMAP.md`](./.opm/ROADMAP.md)
- **Current work:** [`.opm/TASKS.md`](./.opm/TASKS.md)
- **Open questions & decisions** (when present): `.opm/MAP.md`, `.opm/ANSWERS.md`
<!-- OPM:END -->
