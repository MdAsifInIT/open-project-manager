# PR Readiness

## 1. Review loop

1. Resolve the base and record it in Evidence with `git rev-list --count <base>..HEAD` (or `base: none`). First match wins:
   - No Git: review the files changed for this phase; Git, CI, and PR gates become `N/A` candidates.
   - No commits yet: `base: none`; review uncommitted changes only.
   - On the base branch or detached HEAD: ask for a comparison point (branch, tag, or commit); never review a branch against itself.
   - Otherwise: the base branch from Git metadata; ask if ambiguous.
2. Review committed changes against the base, plus uncommitted changes when the tree is dirty, with the host's native reviewer:
   - Codex / ChatGPT: `codex review --base <branch>` and `codex review --uncommitted` (for a tag or commit base, use the subagent route)
   - Claude Code: `/code-review` from the branch when the base is the default branch; otherwise the subagent route
   - Other hosts: an independent subagent reviewing `git diff <base>...HEAD` and `git diff HEAD`
3. Fix actionable findings, add regression tests where useful, re-run the gate and review until clean.
4. Record verified false positives; do not change correct code to silence them.

No reviewer available → blocker. Never silently skip review.

## 2. Merge gates

- [ ] Required CI green on the latest commit.
- [ ] No unresolved review threads.
- [ ] Committed and uncommitted reviews clean.
- [ ] At least one independent approval (self-review + green CI is not enough).
- [ ] Manual test on target runtime documented.
- [ ] No stray diffs, debug logs, temp files, or secrets.
- [ ] `.opm/` docs match the implementation.
- [ ] The phase's `.opm/ROADMAP.md` exit criteria are met.
- [ ] [security-baseline.md](security-baseline.md) checked.

## 3. PR flow

- Open as draft. Mark ready after §1 and every §2 gate except independent approval. Return to draft on major rework or force-push.
- Fork PRs: sync with upstream, CI must run on the merge result, name the upstream base in the description.

## 4. PR description

1. Problem & scope
2. Approach and non-obvious rationale
3. Automated verification: exact commands + results
4. Manual verification: steps, screenshots for UI
5. Known limitations, accepted `N/A` gates, follow-ups
