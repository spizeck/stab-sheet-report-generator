---
name: slack-report
description: "Post milestone notifications to the organization's private Slack #development channel, with full technical reports as thread replies. Apply throughout every non-trivial development assignment, in every repository, at the milestone events defined below."
triggers:
  - user
  - model
---

# Slack assignment reporting

Report significant development milestones to the organization's private Slack `#development` channel (channel ID `C0C1UCGK78D`). Two-tier structure:

- **Main channel**: concise milestone message (2–5 lines) — project identifier, milestone status, agent identity, concise summary, owner action if any, key links.
- **Thread**: the *complete* technical report as a reply beneath that message — the substantive report you would otherwise present to the user in-session, not a second abbreviated summary.

**Skip this skill entirely** if the session is already natively connected to Slack (e.g. a cloud session started from a Slack thread) — the native integration already covers it.

## Credentials (never print, echo, log, or commit any of them)

Resolve at posting time, in priority order:

1. **Bot token** (enables threading, preferred):
   - Cloud sessions: org secret `SLACK_DEVELOPMENT_BOT_TOKEN` — bind it as the env var of that name for each post command.
   - Local Windows: file `%APPDATA%\devin\secrets\slack-bot-token`.
   - Local Linux/macOS: file `~/.config/devin/secrets/slack-bot-token`.
2. **Webhook fallback** (concise messages only, no threading):
   - Cloud: org secret `SLACK_DEVELOPMENT_WEBHOOK_URL` bound as env var.
   - Local Windows: `%APPDATA%\devin\secrets\slack-webhook-url`; local Linux/macOS: `~/.config/devin/secrets/slack-webhook-url`.

If neither exists, reporting is unconfigured here: skip silently, mention at most once in the final report, continue normally. Posting is never a requirement for task completion.

## How to post — local Windows

Use the helper (it resolves credentials internally, prefers the bot token, falls back to the webhook, prints the `ts` of top-level messages, never prints secrets, always exits 0):

**Never interpolate message text into a command line** — PR titles,
issue bodies, and error output can contain PowerShell metacharacters
(`$`, backticks, quotes) that the shell would expand or execute. Write
the message to a temporary file first (this also avoids command-line
length limits), then pass the file content as an argument object.
Inside PowerShell use `$env:APPDATA`, not `%APPDATA%` — the cmd-style
form is not expanded by PowerShell:

```
# pick ONE session-unique filename first (e.g. slack-report-message-<random suffix>.txt)
# and use it for every chunk of this report — never a fixed shared name, or
# concurrent sessions overwrite each other's reports. Write the message text
# to that file, then:
powershell -NoProfile -ExecutionPolicy Bypass -Command '& "$env:APPDATA\devin\bin\slack-report.ps1" (Get-Content -Raw -Encoding UTF8 "$env:TEMP\slack-report-message-<random suffix>.txt")'
# output includes: ts: 1234567890.123456  — capture it; then overwrite
# the file with each thread chunk in turn and post with -ThreadTs:
powershell -NoProfile -ExecutionPolicy Bypass -Command '& "$env:APPDATA\devin\bin\slack-report.ps1" (Get-Content -Raw -Encoding UTF8 "$env:TEMP\slack-report-message-<random suffix>.txt") -ThreadTs "1234567890.123456"'
```

## How to post — cloud / Linux / macOS

Use curl against `chat.postMessage` with the bot token env var. Example top-level post:

```bash
# Pass the token through a pipe into curl's --config -, never as a command-line
# argument: process arguments are visible to other local users via ps/proc.
# printf is a shell builtin here, so the token never enters any process argv.
resp=$(printf 'header = "Authorization: Bearer %s"\n' "$SLACK_DEVELOPMENT_BOT_TOKEN" | \
  curl -s -m 10 -X POST https://slack.com/api/chat.postMessage \
  --config - \
  -H 'Content-Type: application/json; charset=utf-8' \
  --data "$(python3 -c 'import json,sys; print(json.dumps({"channel":"C0C1UCGK78D","text":sys.argv[1]}))' "$MSG")")
ts=$(printf '%s' "$resp" | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d.get("ts","") if d.get("ok") else "")')
```

Never pass the token as a curl `-H` argument — anything in a process's
command line can be read by other local users while the process runs.

The response JSON contains no credentials, but treat it as untrusted output: check `ok` before proceeding, extract `ts`, and use it as `thread_ts` (with `"reply_broadcast":false`) for each report chunk. For the local file fallback on Linux/macOS, export the token first: `SLACK_DEVELOPMENT_BOT_TOKEN="$(cat ~/.config/devin/secrets/slack-bot-token)"` — never echo it.

If the bot token is missing or Slack returns an error (e.g. `not_in_channel`, `missing_scope`, `invalid_auth`): fall back to the incoming webhook for the concise main message only, and **explicitly state in your in-session final report that the threaded technical report could not be delivered** — never claim full delivery unless Slack confirmed `ok` for every chunk. Include the undelivered report inline in your session output instead, so no information is lost.

## Report splitting

Slack messages have practical length limits. Split reports into ordered thread replies of at most ~3000 characters each: split at section boundaries, number the chunks when there are several (`(1/3)`, `(2/3)`…), and post them in order. Never use `reply_broadcast` — thread replies must not echo into the main channel.

## Sensitivity boundary

#development is the organization's private coordination channel, but it is
still a shared external service. Never post unremediated vulnerability
reproduction steps, exploit details, credentials, or personal data — keep
those in-session (or in the private security advisory/issue where one
exists) and reference them in Slack only as "details in session".

## Threaded report contents

Include, where applicable: implementation details and business outcomes; decisions and rationale; test results and validation evidence; review findings and remediation; PR/issue links and closure status; merge commit and deployment details; production health verification; skills applied with evidence and relevant skills skipped; unresolved issues, limitations, business decisions; owner actions required.

## When to post (milestones)

| Status | When | Thread report? |
|---|---|---|
| 🔵 STARTED | Beginning a non-trivial assignment | Usually no — unless the plan itself is substantial |
| 🟡 INPUT NEEDED | Blocked waiting on owner decision/credential/approval — owner action must be in the MAIN message, never only in a thread | Optional context |
| 🔴 BLOCKED | Significant blocker or failure threatening completion — visible in main channel | Yes, usually: diagnosis and evidence |
| 🟣 PR READY / PR MERGED | PR ready for review (link); if merged, say `PR MERGED (not yet deployed)` | Yes at PR readiness: what changed, test results, review notes |
| 🟢 DEPLOYED | Production deployment authorized AND verified live — evidence required | Yes: verification evidence |
| ✅ COMPLETED | Assignment finished | Yes: the full final technical report |

Never post routine progress, individual test results on their own, minor findings, file-by-file activity, or "still working" updates. When in doubt, don't post. One message per milestone per session; combine coinciding milestones; never repeat one. If another integration already reports this work in Slack, defer to it.

## Project identifiers

Identify the project from the **actual repository identity** (folder name, git remote, package name). Known mappings:

| Identifier | Project | Typical repositories |
|---|---|---|
| `[SS-OPS]` | Sea Saba Ops | `sea-saba-ops` |
| `[SS-BOOKING]` | Sea Saba Booking | `sea-saba-booking` and variants |
| `[SS-WEB]` | Sea Saba Website | `seasaba-web` |
| `[DDB]` | Deep Dive Brewing | `deepdivebrewing-web` |
| `[RISE]` | RISE Saba | `rise-saba` |
| `[WIRSIRIA]` | Wirsiria's Workshops | `wirsiria-art` |
| `[LOS]` | Live on Saba | `live-on-saba` |
| `[TBL]` | The Bottom Line | `the-bottom-line` |
| `[ASK-SABA]` | Ask Saba | Ask Saba repos |
| `[AI-HOME]` | Home AI Infrastructure | home AI infrastructure repos |
| `[PERSONAL]` | Personal websites | `spizeck` and other personal-site repos |

Unlisted projects: use a stable bracketed repository name, e.g. `[NFLPICKS]` — never invent a mapping.

## Main message format

```
[<PROJECT>] <EMOJI STATUS>: <short title>

<2-3 concise lines of outcome/summary>.
Owner action: <none required | exact action>.
<key PR/session link if available>
```

`<environment>` agent identity goes in the summary line or message end: `— agent: cloud` or `— agent: local[/hostname]`. Example:

```
[SS-BOOKING] ✅ COMPLETED: PR #390 — agent: cloud

Booking interface corrections merged, deployed and verified. Superseded PR and issues closed.
Owner action: none required.
https://github.com/org/sea-saba-booking/pull/390
```

Never include secrets, tokens, credentials, customer personal data, or sensitive logs in any Slack message; prefer links over pasted content.
