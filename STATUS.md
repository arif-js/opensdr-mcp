# STATUS: open-sdr

> Working state for agents. Read at the start of every session, update before you finish (session protocol: `../../../../AGENTS.md`). Lifecycle and deployment facts (track, live URL, host, published version) live in `../../../STATUS.md`, row **open-sdr**. Durable rules live in `AGENTS.md`.

_Last updated: 2026-12-23 by Claude (Claude Code)_

## Snapshot

| Field | Value |
| :--- | :--- |
| Stage | Live |
| Version | 1.0.1 (source: `package.json`) |
| Branch | main |
| Lifecycle row | `../../../STATUS.md` → open-sdr |

## Current focus

- None set yet. Take it from Arif's request and record it here.

## In progress

- None recorded.

## Waiting on Arif

- None recorded.

## Next up

- None recorded.

## Known issues

- None recorded.

## Session log

### 2026-12-23 · Claude (Claude Code) · Security dependency updates
- Changed: combined Dependabot PRs #2, #3, #4, #5, #6, #7, #8, #9, #10 in one lockfile update. Updates cross-spawn, body-parser, qs, hono, @hono/node-server and fast-uri, plus dev tools undici, vite, esbuild and tsup 9.
- Verified: lint, typecheck, build and tests pass; `npm audit` reports 0 vulnerabilities. No version bump: a fresh npm install of the published version already resolves the fixed versions.

### 2026-12-23 · Claude (Claude Code) · Release skill sync
- Changed: synced the `release-mcp-package` skill from the workspace master. The Glama step now says to check the build steps for a fixed npm version. Updated the GitHub description and topics.
- Verified: `sync_kits.sh --check` is clean. Docs only, no code change.

### 2026-12-23 · Claude (Claude Code) · Dependabot config
- Changed: added `.github/dependabot.yml` (weekly npm, monthly GitHub Actions, minor and patch updates grouped).
- Verified: YAML parses; no code changed. Dependabot starts once this is on the default branch.
- Follow ups: none.

### 2026-12-13 · Claude (Cowork) · Agent setup
- Changed: created this `STATUS.md` from git history and `Web & Others/STATUS.md`; other agent files touched: AGENTS.md.
- Verified: not run (documentation only, no code changed).
- Follow ups: the open items above.
- Recent commits at setup time:
  - `2026-12-13 8f498cd ci: standardize release/CI pipelines, add MCP Registry wait job, drop smithery mcpb`
  - `2026-10-20 e9c0c2a fix: improve memory hygiene, store resilience, and test coverage`
  - `2026-10-16 8a9506e Release 1.0.1`
  - `2026-10-16 daa6e16 Build a Smithery variant of the MCPB bundle`
  - `2026-10-15 aa64d44 Add MCPB bundle for Smithery and one-click Claude Desktop install`

## Earlier history

- None yet.
