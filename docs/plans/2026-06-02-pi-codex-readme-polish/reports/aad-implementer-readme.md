## Task
- Mission: Polish `README.md` for pi-codex as public AI-tooling proof.
- Target: `README.md` in `/home/kcnc/code/tools/pi-codex/.worktrees/polish-readme`.
- Boundaries: Docs-only; no code/package-lock changes.
- Done when: README satisfies Slice 2 acceptance criteria with local verification evidence.
- Expected evidence: metadata inspection, required-section scan, secret/overclaim scan, `git diff --check`, `git status`.

## Context
- Slice: Slice 2 — pi-codex README polish.
- Task package: `docs/plans/2026-06-02-pi-codex-readme-polish`
- Report path: `docs/plans/2026-06-02-pi-codex-readme-polish/reports/aad-implementer-readme.md`
- Worktree: `/home/kcnc/code/tools/pi-codex/.worktrees/polish-readme`
- Branch: `polish-readme`

## Spec compliance
- Strong English pitch in first 30 lines: done; README lines 1-18 introduce bounded Pi/Codex AI tooling, deterministic evidence, structured JSON, timeouts, sandboxes, and debug logs.
- Required sections/tool table: done; `Why this matters`, `Architecture overview`, `Tools`, `Safety and observability`, `Quickstart / install`, and `Verification commands` present; tool table covers all four required tools.
- Truthful behavior: done; claims mapped to `extensions/codex-tools.ts` metadata and code behavior.
- Public safety: done; no local-only setup paths, forbidden phrase, secret-like terms, or overhyped claims found by scan.
- Verification commands: done; README notes there are no npm scripts and documents safe metadata/diff/status checks.

## Verification run
- `node -e "JSON.parse(...package.json...); JSON.parse(...package-lock.json...)"`: passed, `package metadata JSON OK`.
- `npm run`: run for script discovery; no package scripts are defined.
- `git diff --check`: passed.
- README secret/overclaim/local-path scan: passed, no matches.
- Required heading/tool scan: passed; see `verification/local.md`.
- `git status --short --branch`: branch `polish-readme`, changed `README.md` and task package docs only.

## Issues
- None.

## Verdict
- Status: success.
- Goal state: achieved locally.
- Final readiness: ready for owner commit/push/report.
