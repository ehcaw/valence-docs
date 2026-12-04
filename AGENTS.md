# Valence docs: agent instructions

Docs for **Valence**, a filesystem-first, multi-agent harness on Cloudflare. Built with
[Mintlify](https://mintlify.com): MDX pages plus `docs.json`. Theme: `sequoia`, `themeVersion: 2`.

Run `mint instructions` (or `npx mint@latest instructions`) before Mintlify-specific work.

## Source of truth

- Source repo: `IHSten/valence` (local checkout `~/mintlify/valence`).
- Document **`origin/main` only**. Feature worktrees (`~/mintlify/valence-*`) are in-flight
  branches; their features get docs when they merge. If a page needs to mention unmerged work,
  put it behind a `<Warning>` and say it's in progress.
- Never invent product facts. Read the code: `src/schema.ts` (manifest and config fields),
  `src/define.ts` and `src/index.ts` (authoring API), `src/types.ts` (`ToolContext`, events),
  `src/runtime/router.ts` (routes), `src/cli/index.ts` (`HELP`), `README.md`, `DESIGN.md`,
  `docs/ROADMAP.md`.

## Syncing with the source

Last synced source commit: **`4907632`** (origin/main, 2026-12-04).

To update:

1. `git -C ~/mintlify/valence fetch origin`
2. `git -C ~/mintlify/valence log --oneline <last-synced>..origin/main` and
   `git -C ~/mintlify/valence diff <last-synced>..origin/main -- README.md src/ docs/ROADMAP.md agents/ dashboard/README.md valence.config.ts`
3. Map each change to pages (table below), edit them, and update `reference/roadmap.mdx`.
4. Run `mint validate` and `mint broken-links`.
5. Update the "Last synced" commit above, commit, and push to `main`.

| Source | Pages |
|---|---|
| `src/schema.ts` agent manifest | `reference/agent-manifest.mdx`, `agents/*` |
| `src/schema.ts` config | `reference/configuration.mdx` |
| `src/cli/index.ts` | `reference/cli.mdx` |
| `src/runtime/router.ts` | `reference/http-api.mdx`, `channels/http.mdx` |
| `src/types.ts` `ValenceEventBody` | `reference/events.mdx` |
| `src/types.ts` `ToolContext` | `agents/tools.mdx` |
| Slack channel (`src/runtime/channels/`) | `channels/slack.mdx` |
| MCP / GitHub / browser (`src/runtime/mcp`, `src/runtime/github`, `src/runtime/browser`) | `integrations/*` |
| Access, login, service tokens (`src/runtime/access.ts`, `src/cli/oauth.ts`, `src/cli/access-tokens.ts`) | `deploy/authentication.mdx` |
| Fleet dashboard (`dashboard/`, `src/cli/dashboard.ts`) | `deploy/dashboard.mdx` |
| Deploy, containers, secrets (`src/cli`, `src/build`) | `deploy/*` |
| `docs/ROADMAP.md` | `reference/roadmap.mdx` |

## Style

- Active voice, second person ("you"). One idea per sentence.
- Sentence case for headings. Bold for UI elements. Code formatting for files, commands, paths.
- Icons use the Lucide library (`icons.library` in `docs.json`).
- Model IDs in examples match the source repo's agents.
