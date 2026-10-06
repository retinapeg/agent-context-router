# agent-context-router

I wanted a fresh AI agent session to load only the project notes it needs, and to be unable to overwrite a note that changed since it last read it.

## 1. A token-authenticated MCP server, called from Claude Code

[`bridge.py`](bridge.py) is a standard-library MCP server over Streamable HTTP (stateless, JSON responses). It binds `127.0.0.1` only, and any request without the token gets a plain 404.

- **Exposes** four tools: `search`, `fetch`, `create_idea` and `update_idea`. They reach `vault/ideas/synthetic-*.md` only: no delete, no file paths, no other categories. Writes go through `memory.py`, and an update against a stale sha256 is refused.
- **Evidence:** [`evidence/mcp_client_run_2026-10-05.md`](evidence/mcp_client_run_2026-10-05.md). On 5 Oct 2026 a Claude Code session (`claude-code/2.1.289`, protocol `2026-07-28`), registered over HTTP with a bearer-token header, made two `search` calls and one `fetch`. All three audit-log lines are `"ok": true`, and the fetched note's sha256 matches the server's exposure listing.
- **Not shown:** the write tools were not called in that run. It served the three synthetic demo notes. HTTP status codes are inferred from the audit log, not logged. The bridge was built as a test surface for ChatGPT, and no ChatGPT session has connected.

## 2. A deterministic retrieval eval, with the numbers as they came out

[`eval/`](eval/README.md) runs 41 hand-labelled requests over 37 synthetic notes, with no model calls. It measures a selection policy, not a model. 35 of the requests have a required note:

| what chooses the note | every required note retrieved |
| --- | ---: |
| router, given the labelled route and slug (oracle) | 35/35, by construction |
| BM25 top-1 over full note text | 24/35 |
| router, label-free keyword picker standing in for the agent | 21/35 |

**The router is only as good as the choice of note.** Given the correct choice it loads every required note and nothing unrelated. With a label-free picker it does worse than plain BM25.

- The picker cannot select the `job-prep` or `cv-evidence` routes, which is 4 guaranteed misses. On the other 31 requests it scores 21/31 against 24/31 for BM25 top-1.
- How well a real model makes the choice is unmeasured. The labels, fixtures and router come from the same author.
- Every failure case is listed in [`eval/results/summary.md`](eval/results/summary.md).

## The router

`memory.py` returns the chosen note plus a few fixed project files, capped at 12,000 characters, with a sha256 for each. Edits against a stale hash are refused. Two separate Claude Code sessions recovered a demo note with the correct hash, and controls with no file access could not ([`evidence/README.md`](evidence/README.md)).

**Status:** Complete (v1.0.0).

[Technical details →](docs/GUIDE.md) · [Bridge design and known gaps →](docs/chatgpt-bridge.md)
