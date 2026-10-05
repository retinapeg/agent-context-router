# MCP client run against `bridge.py` (2026-10-05)

Status: **client registered; two `search` calls made from a Claude Code session; `fetch` not yet called.**
The request log section below holds the audit lines for that session. HTTP status codes are not logged
anywhere; the 200s are inferred from `"ok": true` and the code path, as explained there.

## Server
- Command: `python3 bridge.py serve --port 0` from the repo root (no `--root`; serves the synthetic demo `vault/`)
- Port: **62083** (ephemeral, chosen by the OS), endpoint `http://127.0.0.1:62083/mcp`
- PID 86248, started 2026-10-05 23:12 (+01:00), Python 3.11.5, stdout/stderr in `out/bridge-serve.log`
- Exposure at start (`python3 bridge.py exposure`): tools `search`, `fetch`, `create_idea`, `update_idea`; 3 notes
  - `vault/ideas/synthetic-comet-idea.md` sha256 `f9bae8bc8978`
  - `vault/ideas/synthetic-kite-idea.md` sha256 `cc43b3172370`
  - `vault/ideas/synthetic-lantern-idea.md` sha256 `920e6c688f3e`
- Token: created with `python3 bridge.py init-token` in `~/.config/agent-context-router/bridge-token` (mode 600).
  The value is deliberately **not** recorded in this file, because `evidence/` is committed.
- Smoke check with curl: `ping` with the bearer token → HTTP 200 `{"result": {}}`; the same request without a token → HTTP 404.

## Registration command
```sh
claude mcp add --transport http notes http://127.0.0.1:62083/mcp \
  --header "Authorization: Bearer $(cat ~/.config/agent-context-router/bridge-token)"
```
The command substitutes the token from the token file; with the literal token inline it is otherwise identical.
Default scope is `local` (this project, this user; stored outside the repo).

Registration was done by the owner outside the recorded session, so the exact command line used is not captured here.
Observed afterwards with `claude mcp get notes`: scope local, type http, URL `http://127.0.0.1:62083/mcp`,
an `Authorization: Bearer` header, status Connected.

## SDK interoperability check run beforehand
`mcp==2.2.0` installed into `.venv` (Python 3.14.7) from `requirements-dev.txt`;
`.venv/bin/python -m unittest -v test_bridge_sdk` → 4 run, 4 passed, 0 skipped, 0 failed. No code changes were needed.

## Server request log
Source: `out/bridge-audit.jsonl`, lines 3–8, copied verbatim. `out/bridge-serve.log` holds only the startup banner
(the handler suppresses the default access log, `bridge.py:521`), so it has no request lines.
(The audit log holds no tokens and no note content: timestamp, user agent, method, protocol era/version, tool, note id, sha256 prefix.)

Claude Code session (`ua` `claude-code/2.1.289 (cli)`, protocol version `2026-07-28`):
```
{"ts": "2026-10-05T23:15:05+01:00", "event": "rpc", "ua": "claude-code/2.1.289 (cli)", "method": "server/discover", "era": "2026", "version": "2026-07-28"}
{"ts": "2026-10-05T23:15:05+01:00", "event": "rpc", "ua": "claude-code/2.1.289 (cli)", "method": "tools/list", "era": "2026", "version": "2026-07-28"}
{"ts": "2026-10-05T23:15:15+01:00", "event": "rpc", "ua": "claude-code/2.1.289 (cli)", "method": "server/discover", "era": "2026", "version": "2026-07-28"}
{"ts": "2026-10-05T23:15:15+01:00", "event": "rpc", "ua": "claude-code/2.1.289 (cli)", "method": "tools/list", "era": "2026", "version": "2026-07-28"}
{"ts": "2026-10-05T23:15:29+01:00", "event": "rpc", "ua": "claude-code/2.1.289 (cli)", "method": "tools/call", "era": "2026", "version": "2026-07-28", "tool": "search", "ok": true, "result_ids": []}
{"ts": "2026-10-05T23:15:33+01:00", "event": "rpc", "ua": "claude-code/2.1.289 (cli)", "method": "tools/call", "era": "2026", "version": "2026-07-28", "tool": "search", "ok": true, "result_ids": ["synthetic-comet-idea", "synthetic-kite-idea", "synthetic-lantern-idea"]}
```

What these lines show:
- **Two `search` calls, both `"ok": true`.** The first is the query `router` (no matches, `result_ids: []`); the second is
  the empty query, which lists all three notes. The audit log does not record query text; the queries are known from the
  client session.
- **No `fetch` call.** The session was asked to fetch the top result for `router`; there was none, so `fetch` was never
  invoked. `fetch` from Claude Code is still unevidenced.
- **HTTP status is inferred, not logged.** The audit log has no status field. For a protocol-era `2026` request,
  `dispatch` returns HTTP 200 only on the success path (`bridge.py:454`); every non-200 path goes through the `RpcError`
  handler, which writes `"ok": false` and an `error` field (`bridge.py:456`). Both `search` lines carry `"ok": true` and
  no `error`, so both were answered with 200. The client side agrees: both calls returned results, not errors.

Later entries (23:17:31–23:17:32, `ua` `claude-code/2.1.289 (sdk-cli)`, `server/discover` and `tools/list` only) come
from `claude mcp list` / `claude mcp get notes` health checks run while writing this file; they are not tool calls.

Entries that predate the client run and are not client evidence:
```
{"ts": "2026-10-05T23:12:21+01:00", "event": "rpc", "ua": "curl/8.7.1", "method": "ping", "era": "handshake"}
{"ts": "2026-10-05T23:15:05+01:00", "event": "auth_failed", "count": 1, "paths": {"/mcp": 1}}
```
(the curl smoke check above, and the unauthenticated curl request, whose `auth_failed` count line was flushed when the
next request was recorded)
