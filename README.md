# OpenClaude — OOM Fix

Fork of [Gitlawb/openclaude](https://github.com/Gitlawb/openclaude) with a fix for the JavaScript heap out-of-memory crash when running multiple concurrent sessions.

## The Problem

When running 3-4 concurrent OpenClaude sessions, after ~15-20 minutes the process crashes with:

```
FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory
```

**Root cause:** The auto-compact circuit breaker in `src/services/compact/autoCompact.ts` permanently disables message history compaction after 3 consecutive failures (e.g., API errors during summarization). From that point, `state.messages` grows unbounded — every turn appends full history + tool results (file contents, diffs, command outputs). With multiple sessions, heap hits ~2GB and Node.js crashes.

Related issues: [#1373](https://github.com/Gitlawb/openclaude/issues/1373), [#1148](https://github.com/Gitlawb/openclaude/issues/1148), [#1258](https://github.com/Gitlawb/openclaude/issues/1258)

## The Fix

Two layers of protection in `src/services/compact/autoCompact.ts`:

### 1. Emergency Prune (always active)
When message count exceeds `OPENCLAUDE_EMERGENCY_MESSAGE_CAP` (default: 800), force-prunes to system messages + last 30 messages. Works even when compaction is disabled.

### 2. Circuit Breaker Fallback
When the circuit breaker is active (compaction cooling down) and messages exceed `OPENCLAUDE_HARD_MESSAGE_CAP` (default: 500) or tokens exceed `OPENCLAUDE_HARD_TOKEN_CAP` (default: 150k), aggressively prunes old messages keeping only:
- System messages
- Last 20 turns
- Tool error messages (for debugging)

## How to Apply

### Option A: Use this fork directly

```bash
git clone https://github.com/Sup4ikX/openclaude-oom-fix.git
cd openclaude-oom-fix
bun install
bun run build
node dist/cli.mjs
```

### Option B: Patch your existing installation

Copy the changed function `autoCompactIfNeeded` from `src/services/compact/autoCompact.ts` into your installed OpenClaude. The diff is minimal — two code blocks added:

1. **At the start of `autoCompactIfNeeded`** (after `DISABLE_COMPACT` check): emergency prune block
2. **Inside the `breakerState.action === 'skip'` branch**: circuit breaker fallback block

### Option C: Apply as git patch

```bash
cd /path/to/your/openclaude
git remote add patch https://github.com/Sup4ikX/openclaude-oom-fix.git
git fetch patch
git cherry-pick <commit-hash>
bun run build
```

## Environment Variables for Tuning

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENCLAUDE_EMERGENCY_MESSAGE_CAP` | `800` | Force-prune when message count exceeds this |
| `OPENCLAUDE_HARD_MESSAGE_CAP` | `500` | Prune during circuit breaker when exceeded |
| `OPENCLAUDE_HARD_TOKEN_CAP` | `150000` | Prune during circuit breaker when token count exceeded |

## Upstream

Based on OpenClaude v0.15.0. Track upstream at [Gitlawb/openclaude](https://github.com/Gitlawb/openclaude).

## License

Same as upstream — see [LICENSE](LICENSE).
