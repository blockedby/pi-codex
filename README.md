# pi-codex-tools

Pi tools backed by deterministic web evidence and short-lived Codex CLI sessions.

## Tools

- `web_search_codex`
- `web_fetch_codex`
- `apply_patch_codex`
- `codex_task`

The web tools are evidence-first: they fetch/search deterministically, then optionally use Codex only to summarize the returned evidence. The coding tools spawn Codex CLI sessions for bounded tasks. These tools do not directly call Codex internal private tool APIs.

## Requirements

- `pi`
- `codex`
- Node.js
- Codex already authenticated
- Optional: `BRAVE_SEARCH_API_KEY` for Brave Search API results. Without it, `web_search_codex` falls back to DuckDuckGo HTML search.

Check:

```bash
which codex
codex --help
```

## Install / enable in Pi

From the package directory:

```bash
npm install
```

Enable globally for all Pi sessions:

```bash
pi install .
```

Enable only for the current project/repository:

```bash
pi install -l .
```

Check that Pi sees the package:

```bash
pi list
```

Expected global install output includes something like:

```text
User packages:
  ../../code/tools/pi-codex
    /absolute/path/to/pi-codex
```

If Pi is already running, reload extensions/resources:

```text
/reload
```

Or restart Pi.

You can also run without installing, for a one-off test:

```bash
pi -e ./extensions/codex-tools.ts
```

Or copy the extension manually:

```bash
mkdir -p ~/.pi/agent/extensions
cp extensions/codex-tools.ts ~/.pi/agent/extensions/codex-tools.ts
```

## Test

Start Pi and ask:

```text
Use web_search_codex to search for the latest OpenAI Codex CLI docs.
```

Or run Pi with explicit tools:

```bash
pi --tools read,write,edit,bash,web_search_codex,web_fetch_codex,apply_patch_codex,codex_task
```

## Debugging

Codex subprocess runs write debug logs to the system temp directory:

```text
/tmp/pi-codex-tools/
```

Each log contains:

* prompt
* Codex CLI args
* stdout
* stderr
* exit code

## Notes

`web_search_codex` uses Brave Search API when `BRAVE_SEARCH_API_KEY` is set, otherwise DuckDuckGo HTML search. `web_fetch_codex` performs a real HTTP fetch and extracts text/markdown with Readability/Turndown. Codex summarization is optional and must use only the deterministic evidence.

The coding-agent tools intentionally start with `codex exec --json` because it is simple.

A future version can use `codex app-server` for:

* persistent sessions
* streaming events
* structured approval handling
* better thread lifecycle management

## Testing checklist

After implementation, run:

```bash
npm install
```

Then in a project directory:

```bash
pi -e ./extensions/codex-tools.ts
```

Test each tool manually from Pi.

### Test `web_search_codex`

Prompt to Pi:

```text
Use web_search_codex to search for "OpenAI Codex CLI app-server" and show me the top 3 URLs.
```

Expected behavior:

```json
{
  "ok": true,
  "provider": "brave or duckduckgo-html",
  "results": [
    {
      "title": "...",
      "url": "...",
      "snippet": "...",
      "source": "...",
      "date": "..."
    }
  ],
  "summary": "..."
}
```

### Test `web_fetch_codex`

Prompt to Pi:

```text
Use web_fetch_codex to fetch https://example.com and summarize it.
```

Expected behavior:

```json
{
  "ok": true,
  "url": "https://example.com",
  "final_url": "https://example.com/",
  "status": 200,
  "content_type": "text/html",
  "title": "Example Domain",
  "text": "...",
  "markdown": "...",
  "raw_text": "...",
  "summary": "... or null",
  "error": null
}
```

### Test `apply_patch_codex`

Create a small repo file:

```bash
echo 'hello' > hello.txt
git init
git add hello.txt
git commit -m init
```

Ask Pi:

```text
Use apply_patch_codex to change hello.txt from hello to hello world.
```

Expected behavior:

```json
{
  "applied": true,
  "dry_run": false,
  "files_changed": ["hello.txt"],
  "summary": "...",
  "diff": "...",
  "error": null
}
```

### Test `codex_task`

Ask Pi:

```text
Use codex_task to inspect this repo and tell me what package manager it uses. Do not modify files.
```

Expected behavior:

```json
{
  "success": true,
  "summary": "...",
  "files_changed": [],
  "tests_run": [],
  "diff": null,
  "error": null,
  "notes": []
}
```

## Known issues to expect

### 1. Codex JSONL output may not match parser assumptions

The implementation is defensive, but `codex exec --json` event shapes may vary. The parser tries:

```text
1. Parse each stdout line as JSON.
2. Extract likely text fields.
3. Parse JSON object inside that text.
4. Fallback to raw stdout JSON extraction.
```

If it fails, inspect the debug log in:

```text
/tmp/pi-codex-tools/
```

Then update:

```ts
extractLikelyText()
```

to match the actual Codex event shape.

### 2. Codex may return markdown despite the prompt

The parser handles fenced JSON:

````md
```json
{ ... }
```
````

but not all malformed JSON. Keep prompts strict.

### 3. Some pages cannot be fetched with plain HTTP

`web_fetch_codex` is deterministic and honest: if a site blocks HTTP clients, redirects forever, requires JavaScript, or requires login, it returns `ok:false` instead of inventing content. A future version can add a Playwright/browser fallback for JS-heavy pages.

### 4. Codex summaries are derived, not source of truth

For `web_search_codex` and `web_fetch_codex`, use returned raw results/text/markdown as source evidence. Codex summaries are convenience summaries only.

### 5. `apply_patch_codex` is agentic, not direct

For deterministic patch application, a native Pi `apply_patch` tool is better. This one asks Codex to apply the patch.

### 6. Approval policy

MVP uses:

```text
--ask-for-approval never
```

This prevents hanging on approval prompts. If Codex needs approval, it should fail rather than block forever.

## Better v2 design

After MVP works, replace subprocess-per-call with a persistent App Server client:

```text
Pi extension
  -> starts codex app-server --listen stdio://
  -> creates thread/session
  -> sends user task
  -> listens to JSON-RPC events
  -> handles approvals
  -> returns final JSON
```

Keep the same Pi-facing tool names:

```text
web_search_codex
web_fetch_codex
apply_patch_codex
codex_task
```

Only swap the backend implementation from:

```text
codex exec --json
```

to:

```text
codex app-server
```

That preserves the Pi tool interface while improving performance and control.
