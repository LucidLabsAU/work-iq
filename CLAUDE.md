# Work IQ — Copilot CLI Plugin Marketplace

GitHub Copilot CLI plugin marketplace shipping three plugin packages (`workiq`, `microsoft-365-agents-toolkit`, `workiq-productivity`). `workiq` references the externally-published `@microsoft/workiq` MCP server (npm). Upstream retired `workiq-preview` with WorkIQ 3.0.0; declarative-agent work is delegated to the separate WIQD plugin. No build step — distribution is via the marketplace registry; guidance tests run in `workiq-guidance.yml`.

> **Precedence**: Inherits global (`~/.claude/CLAUDE.md`), workspace (`~/Documents/GitHub/CLAUDE.md`), and org (`LucidLabsAU/CLAUDE.md`). This file owns only repo-specific concerns.

## Commands

```bash
# Install plugins by path so local edits are picked up
copilot plugin install ./plugins/workiq
copilot plugin install ./plugins/microsoft-365-agents-toolkit
copilot plugin install ./plugins/workiq-productivity
copilot plugin list
copilot plugin uninstall <name>

# JSON lint a manifest change before commit
jq . marketplace.json
jq . .claude-plugin/marketplace.json

# Guidance tests (CI also runs test:oracle and test:static after npm ci)
node --test plugins/workiq/tests/guidance.test.mjs
```

After editing a SKILL.md or any plugin file, the running Copilot CLI session will not reload it — uninstall + reinstall the affected plugin and restart the session.

## Architecture

### Two marketplace registries (keep in sync)

There are **two** marketplace manifests listing the same three plugins. Both must stay aligned when a plugin is added/removed/renamed/versioned:

| File | Consumed by |
| --- | --- |
| `marketplace.json` (repo root) | GitHub Copilot CLI (`/plugin marketplace add microsoft/work-iq`) |
| `.claude-plugin/marketplace.json` | Claude Code marketplace tooling |

Upstream adopted a universal structure — the two files are currently content-identical (plugin `name`, `source`, `version`, `description`). Keep them identical when editing. (The old `.github/plugin/marketplace.json` was removed upstream.)

### Plugin layout convention

```text
plugins/<plugin-name>/
├── .mcp.json               # OPTIONAL — only if plugin exposes an MCP server (`workiq/`)
├── README.md               # Required
└── skills/<skill-name>/
    ├── SKILL.md            # Required — YAML frontmatter (name, description) + body
    └── references/         # Optional supporting docs
```

`workiq-productivity` and `microsoft-365-agents-toolkit` are skills-only (no `.mcp.json`). Don't add a `.mcp.json` to a skills-only plugin.

### Tenant admin scripts (PowerShell)

`scripts/Enable-WorkIQToolsForTenant.ps1` and `scripts/Verify-WorkIQTenant.ps1` provision missing MCP Server service principals (Work IQ Tools, Mail, Calendar, Teams, OneDrive, SharePoint, Word, Admin, Me, M365 Copilot) for tenants hitting AADSTS650052 / "Access Denied" on the one-click consent URL. Documented in `ADMIN-INSTRUCTIONS.md` — not run as part of repo development.

## Repo-specific gotchas

- **SKILL.md `description` hard limit: 1024 characters.** Copilot CLI silently drops skills whose description exceeds this — there is git history of a fix (`fdd3e11`) that trimmed descriptions for exactly this reason. Count characters before saving.
- Description should embed natural-language trigger phrases ("USE THIS SKILL when…", "Trigger phrases include…") — that string is what the Copilot router matches against.
- **No Node project.** No `package.json`, `node_modules`, or build step at the repo root. Node 20+ is a runtime prerequisite for end users running `npx -y @microsoft/workiq mcp`, not a dev dependency here.
- **Not the MCP server source.** `@microsoft/workiq` is built and published from `github.com/microsoft/work-iq-mcp` (see `server.json`). Don't look here for MCP tool implementations — only the skill prompts that drive them.
- **Required touch points** when adding/renaming/removing a plugin (see `CONTRIBUTING.md`): plugin directory, both `marketplace.json` files, root `README.md` plugin table, `PLUGINS.md` catalogue, `AGENTS.md`. `AGENTS.md` is the primary AI agent context document — treat it as a required edit.
- **`EULA/` is legal artefacts.** ~40 localised `.docx` files of pre-release licence terms — do not edit.
- **No test suite.** "Testing" per `CONTRIBUTING.md` means: validate `.mcp.json` is valid JSON, confirm the MCP server starts, verify skill docs are accurate.

## Upstream sync (manual, weekly)

`lucidlabs/main` is protected (no force-push, PR only, CodeQL required), so there is no scheduled sync. Bring `microsoft/work-iq` in through a PR merged with a **merge commit, never squash** — squashing drops upstream ancestry and every later sync conflicts.

```bash
git fetch upstream && git fetch origin
git switch -C chore/sync-upstream origin/lucidlabs/main
git merge --no-ff upstream/main          # resolve any conflicts, commit
git push -u origin chore/sync-upstream
gh pr create --base lucidlabs/main --fill
gh pr merge --merge --auto               # merge commit once CodeQL passes
```

`main` mirrors upstream unchanged: `git push origin upstream/main:main` (fast-forward only).
