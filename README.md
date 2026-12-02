<p align="center">
  <img src="./assets/icon.svg" width="96" height="96" alt="open-project-manager logo" />
</p>

<h1 align="center">open-project-manager</h1>

<p align="center">
  <em>Minimal, markdown-driven project manager and engineering workflow plugin for AI coding assistants.</em>
</p>

## Installation

### Claude Code

```bash
claude plugin marketplace add MdAsifInIT/open-project-manager
claude plugin install open-project-manager@open-project-manager
```

Skills are namespaced: `/open-project-manager:opm init`.

### ChatGPT / Codex

```bash
codex plugin marketplace add MdAsifInIT/open-project-manager
codex plugin add open-project-manager@open-project-manager
```

Or install **Open Project Manager** from the Plugins Directory in the ChatGPT desktop app. Invoke with `$opm init`.

### Antigravity (IDE & CLI)

```bash
agy plugin install https://github.com/MdAsifInIT/open-project-manager
```

Or clone manually into `~/.gemini/config/plugins/open-project-manager` (global) or `<workspace>/.agents/plugins/open-project-manager` (workspace). Invoke with `/opm init`. `rules/AGENTS.md` loads as always-on agent rules.

## Skills

- **`opm`**: Project lifecycle: `init` → `plan` → `execute` → `review` → `advance`. Phase state (`Draft → Approved → Implemented → Reviewed → Done`) lives in `.opm/TASKS.md`. `init` also writes `CLAUDE.md` with `@AGENTS.md` so Claude Code loads the project rules.
- **`fs-ai`**: Build and troubleshoot full-stack AI apps (Next.js + FastAPI).

## Layout

| Path | Used by |
| --- | --- |
| `skills/` | All platforms |
| `.codex-plugin/plugin.json` | ChatGPT / Codex manifest |
| `.agents/plugins/marketplace.json` | ChatGPT / Codex marketplace |
| `.claude-plugin/` | Claude Code manifest + marketplace |
| `.antigravity-plugin/plugin.json` | Antigravity manifest |
| `rules/AGENTS.md` | Antigravity only: global always-on baseline |

No root `plugin.json`: OpenAI and Antigravity both read that path with incompatible schemas. When releasing, bump `version` in all three `plugin.json` files; CI (`.github/workflows/validate.yml`) checks they match.

## Credits

- **Idea & Inspiration**: **[titus-ai](https://github.com/christitustech/titus-ai)** by Chris Titus.
