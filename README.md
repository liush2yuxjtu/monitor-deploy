# /monitor-deploy

Generic runtime-log watcher for Claude Code. Originally written for a Vercel codex-pdf deploy; refactored so any project can drop it in, point it at their runtime logs, supply a request-id regex + a seed of known signatures, and get the same auto-classify / dedupe / surface loop.

## What it does

1. Pulls runtime logs from your platform (Vercel MCP / `kubectl logs` / `tail -F` files / stdin pipe).
2. Groups lines by a configurable request-id regex into per-request "jobs".
3. Classifies each job as `success-fast` / `success-slow` / `known-bug` / `new-signature` / `out-of-scope-anomaly`.
4. Deduplicates new signatures via a SHA-1 fingerprint over `(error-class, first-80-chars-of-msg, route)`.
5. Writes the audit trail to `<issues_dir>/`:
   - `auto-NNNN-*.md` for **NEW** bug signatures (P0, dispatches to `/afk-agents`)
   - `case-NNNN-*.md` for slow successes + known-bug hits (P3, audit only)
   - `anomaly-NNNN-*.md` for out-of-scope findings (operator-resolved)
   - `auto-INDEX.md` as the append-only ledger
6. Surfaces NEW bugs as a macOS notification + a one-line stdout summary.
7. Pairs with `/loop 5m /monitor-deploy` for a continuous tail (most ticks are no-ops).

## Quickstart

```bash
# 1. Drop the skill into your Claude Code skills dir (already there if you
#    installed via the marketplace; otherwise copy this repo to
#    ~/.claude/skills/monitor-deploy/).

# 2. In your project root, copy the example config:
cp ~/.claude/skills/monitor-deploy/monitor-deploy.config.example.yaml \
   ./monitor-deploy.config.yaml

# 3. Edit the config for your stack:
#    - log_source.type (vercel | command | file_tail | stdin)
#    - reqid_pattern (your project's request-id format)
#    - notification.title (so macOS alerts are recognizable)

# 4. Seed your known-bug list (or let it start empty):
cp ~/.claude/skills/monitor-deploy/examples/bug-signatures.example.json \
   ./.agent/bug-signatures.json
$EDITOR ./.agent/bug-signatures.json

# 5. One-shot run:
/monitor-deploy

# 6. Or schedule a continuous tail:
/loop 5m /monitor-deploy
```

## Wiring examples

### Vercel (Next.js with per-request id tagging)

```yaml
log_source:
  type: vercel
  environment: production
  limit: 100
reqid_pattern: '\[(api|render|generate) ([a-z0-9]{6,12})\]'
notification:
  title: "vercel-<your-project>: new bug signature"
```

Requires the Vercel MCP server to be loaded in your Claude Code session (`mcp__plugin_vercel_vercel__*` tools). If absent, the skill writes an `anomaly-0001-vercel-mcp-unavailable.md` so you know why no logs came through.

### Self-hosted FastAPI on k8s

```yaml
log_source:
  type: command
  cmd: "kubectl logs -n prod -l app=api --since=<lookback> --tail=200"
reqid_pattern: '\[([a-z_]+) ([a-f0-9\-]{36})\]'  # structlog UUIDs
```

### Logs on disk (Docker compose / bare metal)

```yaml
log_source:
  type: file_tail
  paths:
    - /var/log/myapp/api.log
    - /var/log/myapp/worker.log
```

The skill tracks per-path byte offsets in `.agent/monitor-state.json` so each tick only processes new lines. Re-rotations don't replay old errors.

## Output contract

Every tick writes to (at most) 4 files in `<issues_dir>/`:

| File kind | Filename | When | Dispatched by `/afk-agents`? |
|---|---|---|---|
| Auto-issue | `auto-NNNN-<slug>.md` | A new bug signature never seen before | **Yes** (`triage: ready-for-agent`, P0) |
| Case | `case-NNNN-<reqId>-<kind>.md` | Slow success or known-bug hit | No (`triage: in-review`, P3) — audit only |
| Anomaly | `anomaly-NNNN-<slug>.md` | Out-of-scope signal (deploy error, log source unreachable, etc.) | No (`triage: blocked`, P2) — operator-resolved |
| Index | `auto-INDEX.md` | Every tick, append-only | n/a — ledger for human `/afk-agents` to read |

The three file counters are independent monotonic series. Don't share a counter — files are easy to filter by `case-*` / `auto-*` / `anomaly-*` prefix.

## What it is NOT

- **Not a CI linter.** It watches runtime, not test runs.
- **Not a debugger.** It surfaces bugs; you (or a subagent) fix them.
- **Not a metrics dashboard.** It writes markdown, not PromQL.
- **Not a pager.** Notifications are macOS `osascript`, not PagerDuty.

If you need those, the auto-issues it files can be wired into your existing triage flow.

## License

MIT.
