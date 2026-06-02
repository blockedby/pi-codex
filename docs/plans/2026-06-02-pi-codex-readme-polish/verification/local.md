# Local verification

## package metadata JSON
package metadata JSON OK

## npm run (script discovery)

## git diff --check
passed

## README secret/overclaim/local-path scan
no matches

## Required heading/tool scan
9:## Why this matters
20:## Architecture overview
46:| `web_search_codex` | Search the public web through Brave Search API when `BRAVE_SEARCH_API_KEY` is set, otherwise DuckDuckGo HTML search. | Returns provider results first; optional Codex summary is constrained to those titles, URLs, snippets, dates, and sources. | 120 seconds |
47:| `web_fetch_codex` | Fetch an HTTP/HTTPS URL and extract text, markdown, and raw text. | Returns fetched response metadata and extracted content; optional Codex summary is constrained to the fetched evidence. | 120 seconds |
48:| `apply_patch_codex` | Ask Codex to validate or apply an explicit patch in a repository. | Returns structured patch status, changed files, summary, diff/error details, and debug log path. Dry run uses a read-only sandbox. | 180 seconds |
49:| `codex_task` | Delegate a bounded coding, debugging, review, migration, or test-fixing task to Codex. | Returns Codex's structured result with summary, files changed, tests run, diff/error details, and notes. | 900 seconds |
51:## Safety and observability
57:- **Safe URL checks:** `web_fetch_codex` accepts only `http` and `https`, blocks localhost/loopback/link-local metadata hosts, and rejects likely internal suffixes such as `.local`, `.internal`, and `.localhost`.
58:- **Subprocess boundaries:** Codex coding tools run through `codex exec --json`; `codex_task` defaults to `workspace-write` with approval policy `never`, while `apply_patch_codex` dry runs use `read-only`.
67:- Optional: `BRAVE_SEARCH_API_KEY` for Brave Search API results. Without it, `web_search_codex` falls back to DuckDuckGo HTML search.
78:## Quickstart / install
123:Use web_search_codex to search for "OpenAI Codex CLI app-server" and show the top 3 URLs.
129:Use web_fetch_codex to fetch https://example.com and summarize it.
135:Use apply_patch_codex to dry-run this patch and report changed files and errors.
141:Use codex_task to inspect this repository and tell me what package manager it uses. Do not modify files.
144:## Verification commands
165:### `web_search_codex`
184:### `web_fetch_codex`
202:### `apply_patch_codex`
215:### `codex_task`
231:- `web_search_codex` uses Brave Search API when `BRAVE_SEARCH_API_KEY` is set; otherwise it falls back to DuckDuckGo HTML search.
232:- `web_fetch_codex` performs a plain HTTP fetch and uses Readability/Turndown extraction. If a site blocks HTTP clients, requires login, needs JavaScript rendering, or redirects indefinitely, the tool should report failure instead of inventing content.
234:- `apply_patch_codex` is agentic patch application. For tiny deterministic edits, a native editor or patch tool is usually simpler.

## git status
## polish-readme...origin/main
 M README.md
?? docs/
