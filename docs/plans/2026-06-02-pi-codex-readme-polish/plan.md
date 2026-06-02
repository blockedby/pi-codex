# Plan: pi-codex README polish

## Task intake
Goal: Polish `README.md` so `blockedby/pi-codex` is a strong public AI-tooling proof for the GitHub portfolio.

In scope:
- Rewrite README content in English.
- Make the first 30 lines clearly pitch AI tooling relevance.
- Include required sections: `Why this matters`, architecture overview, tool table for `web_search_codex`, `web_fetch_codex`, `apply_patch_codex`, `codex_task`, `Safety and observability`, quickstart/install, and verification commands.
- Preserve truthful implementation behavior only.

Out of scope / do-not-touch:
- No code changes.
- Do not commit pre-existing dirty primary-checkout `package-lock.json` drift; this isolated worktree starts clean from `origin/main`.
- No private/local machine paths in public README.
- No secrets, raw logs, credentials, private URLs, or forbidden public phrase.

Done state:
- README satisfies acceptance criteria and verification commands are documented from real package metadata.
- Local verification evidence recorded.
- Safe commit/push if auth allows.
- Final report written to `/tmp/github-portfolio-backlog.vBLiBN/slice-2-pi-codex-report.md`.

Blocking unknowns: none. Package has no npm scripts, so verification commands must not claim nonexistent `npm test`/`npm run` scripts.

## Repo orientation
Project shape:
- `package.json`: package name `pi-codex-tools`, no `scripts`, Pi extension entry `./extensions/codex-tools.ts`, skills under `./skills`.
- `extensions/codex-tools.ts`: registers four Pi tools; uses deterministic search/fetch and Codex subprocesses for summarization/delegation.
- `skills/codex-tools/SKILL.md`: installed skill/runbook for tool usage.
- Current README is accurate but MVP-style and contains a local-only example path in expected `pi list` output.

Relevant verification commands:
- `node -e "JSON.parse(require('fs').readFileSync('package.json','utf8')); JSON.parse(require('fs').readFileSync('package-lock.json','utf8')); console.log('package metadata JSON OK')"`
- `npm run` to prove no scripts exist (non-destructive metadata check).
- `git diff --check`.
- `rg` secret/overclaim scan over README.
- `git status --short --branch`.

## Reuse discovery
Truthful behavior to preserve from code:
- `web_search_codex`: deterministic search via Brave when `BRAVE_SEARCH_API_KEY` exists, otherwise DuckDuckGo HTML; optional Codex summarization over returned results only; max results clamped 1-10; default timeout 120s.
- `web_fetch_codex`: `assertSafePublicUrl` allows only http/https and blocks localhost, loopback/link-local metadata host, `.local`, `.internal`, `.localhost`; extracts text/markdown/raw text; optional Codex summary over fetched evidence; default timeout 120s.
- `apply_patch_codex`: asks Codex to validate/apply explicit patch with structured result; dry run uses read-only sandbox, apply uses workspace-write; default timeout 180s.
- `codex_task`: delegates bounded tasks to Codex with default workspace-write sandbox and approval policy `never`; default timeout 900s.
- Debug logs are JSON files under OS temp dir `pi-codex-tools` with prompt, args, stdout, stderr, exit code, timestamps.
- Tools return structured JSON-like payloads and include raw evidence/log path/error details where relevant.

Existing README patterns to keep where useful:
- Requirements list (`pi`, `codex`, Node.js, Codex auth, optional Brave API key).
- Install via `npm install`, `pi install .`, `pi install -l .`, `/reload`, one-off `pi -e ./extensions/codex-tools.ts`.
- Manual tool examples and known limitations.

## Missing pieces
- Strong opening pitch and portfolio-ready narrative.
- `Why this matters` section.
- Architecture overview.
- Tool table covering all four tools.
- `Safety and observability` section.
- Quickstart/install section without local-only paths.
- Verification commands section based on actual metadata/scripts.
- README scan for prohibited phrase, secrets, overclaiming, and local-only paths.

## Ownership model
Keep slice whole. One docs-only README polish task is enough; delegate implementation to one `aad-implementer` for README editing and local checks, then owner verifies and reports.

## Plan tasks

### Task 1: README public AI-tooling polish
Goal:
- Make README communicate pi-codex as bounded, inspectable AI tooling while preserving exact implementation truth.

Boundary:
- System area: documentation only.
- Primary verification: README inspection plus metadata/grep/git checks.

Existing pattern / reuse:
- Reuse `package.json`, `extensions/codex-tools.ts`, existing README install/test examples.

Missing change:
- Rewrite README with required sections, tool table, architecture overview, safety/observability, quickstart, verification commands.

Scope / likely files:
- `README.md` only.
- Optional task package report/progress files under `docs/plans/2026-06-02-pi-codex-readme-polish/`.

Acceptance criteria:
- First 30 lines contain a strong English pitch and clear AI-tooling relevance.
- Required sections and all four tool names are present.
- No local-only paths implying another machine can use this local setup; no secrets; no overhyped claims; no forbidden public phrase.
- Behavior claims match code: deterministic evidence first, optional Codex summarization/delegation, structured JSON, debug logs, timeouts, safe URL checks.
- Verification commands are documented without inventing npm scripts.

Test plan:
- Positive: inspect README heading/first 30 lines and required headings/tool table.
- Negative: `rg` README for forbidden phrase, common secret/token patterns, overhype/autonomy claims, and `/home|/tmp|~/.pi` local setup claims.
- Edge cases: confirm `package.json` has no scripts before documenting verification commands.
- Manual: none beyond README inspection.

Dependencies:
- Depends on: none.
- Blocks: final slice verification/report.
- Can run parallel with: none.

Executor:
- `aad-implementer`.

## Execution ledger
- 2026-06-02: Owner created isolated worktree `.worktrees/polish-readme` on branch `polish-readme`. `.worktrees/` was not repo-ignored, so owner added it to local `.git/info/exclude` only.
- 2026-06-02: Owner created task package and plan. Ready for implementer dispatch.

## Acceptance verification evidence
- First 30 lines / AI-tooling pitch: passed by owner inspection; excerpt recorded in terminal and README lines 1-18.
- Required sections and tool table: passed via `rg` heading/tool scan in `verification/local.md`.
- Package metadata/scripts: passed JSON parse; `npm run` confirmed no scripts to document.
- Public safety scan: passed with no matches for forbidden phrase, common overclaim phrases, secret-like terms, or local path patterns.
- Whitespace: `git diff --check` passed.
- Status: `git status --short --branch` recorded in `verification/local.md`.

## Final slice state
- Task 1: done.
- Blockers: none.
- Follow-ups: none.
