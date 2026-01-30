---
name: openclaw-repo-xray
description: Monitor the OpenClaw GitHub repo (openclaw/openclaw) manually or on a schedule to find strong Issue↔PR connections, avoid duplicate/auto-linked comments, append to the monitor history file, and send a single Telegram report in the canonical format.
---

# OpenClaw repo Xray (repo triage + Telegram report)

Canonical location of state/history:
- History (append-only): `/home/dev/clawdbot/agents/moltbot/memory/moltbot-monitor-history.md`

## Hard rules

1) **History is append-only**
- Only append a new “Rodada” section.
- Do not rewrite or delete previous rounds.

2) **Never post duplicate links**
Before commenting on an issue/PR, verify:
- GitHub already auto-linked the PR/issue in the timeline (cross-reference/connected)
- A commit already references the issue
- A human comment already made the same link

3) **Telegram output must be ONE message**
- No “thinking out loud”, no progress narration.
- Reply with only the final report (use the template below).

## Workflow (manual or cron)

### 1) Read history and decide the next round number
```bash
cat /home/dev/clawdbot/agents/moltbot/memory/moltbot-monitor-history.md
```

### 2) Snapshot current open items
```bash
gh issue list --repo openclaw/openclaw --state open --limit 50 --json number,title,createdAt
gh pr list --repo openclaw/openclaw --state open --limit 50 --json number,title,createdAt
```

### 3) Build a shortlist of strong connections (max 5)
For each candidate link, confirm it’s not duplicated:

**Timeline check (auto-links):**
```bash
gh issue view <num> --repo openclaw/openclaw --json timeline --jq '.timeline[] | select(.type=="cross-referenced" or .type=="connected")'
```

**Comments check (human duplicates):**
```bash
gh issue view <num> --repo openclaw/openclaw --json comments --jq '.comments[].body' | rg -i "#<OTHER_NUMBER>|fixes|closes|addresses|related|linked"
```

### 4) Post comments (only if they add value)
```bash
gh issue comment <num> --repo openclaw/openclaw --body '<short helpful link + why>'
```

### 5) Append the round to history + update totals
- Append one new “Rodada …” section to the bottom.
- Update totals in “Estatísticas Globais” (top).
- Add newly commented issues/PRs into “Já Analisados”.

### 6) Send the Telegram report (canonical format)
Use this exact template (fill with real data):
- `references/telegram-report-template.md`

## Activity stats (4h window)
To produce the “📈 ATIVIDADE (4h)” section, compute counts for the last window using GitHub Search totals (fast + accurate):

- Determine a window start (prefer: last snapshot timestamp; fallback: now-4h).
- Use `gh api` and `total_count`:

```bash
# PRs created in window
START='<ISO8601>'
REPO='openclaw/openclaw'

gh api search/issues -f q="repo:$REPO is:pr created:>=$START" --jq '.total_count'

# PRs closed (not merged) in window
gh api search/issues -f q="repo:$REPO is:pr closed:>=$START -is:merged" --jq '.total_count'

# PRs merged in window
gh api search/issues -f q="repo:$REPO is:pr merged:>=$START" --jq '.total_count'

# Issues created in window
gh api search/issues -f q="repo:$REPO is:issue created:>=$START" --jq '.total_count'

# Issues closed in window
gh api search/issues -f q="repo:$REPO is:issue closed:>=$START" --jq '.total_count'
```

Store the snapshot in `/home/dev/clawdbot/agents/moltbot/memory/moltbot-stats-history.json` (append a new snapshot) so the next run can compute the next window cleanly.
