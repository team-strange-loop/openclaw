---
name: openclaw
description: "This skill should be used when the user asks to 'openclaw', 'open claw', 'gateway', '게이트웨이', 'manage agents', 'deploy agent', 'claw status', 'monitor claw', 'evaluate agent', 'cron job', 'add channel', '에이전트 배포', '크론 추가', '채널 관리', or wants to manage an OpenClaw self-hosted AI gateway — configuring agents, channels, skills, cron jobs, monitoring health, and evaluating session quality."
version: 0.1.0
user-invocable: true
---

# OpenClaw Management Skill

Manage the OpenClaw self-hosted AI gateway. Four orthogonal axes: **Configure**, **Deploy**, **Monitor**, **Evaluate**. Each axis is independent — use any sub-command without prerequisite ordering.

## Trigger

- `/openclaw` or `/openclaw status` — Quick overview (gateway + channels + agents)
- `/openclaw configure` — Setup and configuration
- `/openclaw deploy` — Agent, skill, and cron management
- `/openclaw monitor` — Live monitoring and health checks
- `/openclaw evaluate` — Session review and quality assessment

## Allowed Tools

Read, Write, Edit, Bash, Glob, Grep, WebFetch, AskUserQuestion

## Prerequisites

OpenClaw CLI must be installed locally (for local management) or SSH access to the remote host (for remote deployment). Verify:
```bash
openclaw --version        # local
ssh <remote> "openclaw --version"  # remote
```

If not installed, guide the user:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
```

## Remote Connection

This skill supports a **local-develop, remote-deploy** workflow. Skills are authored and tested locally in this repo, then deployed to a remote OpenClaw gateway.

### Connection Config

Remote connection info is stored **per working directory** at `.openclaw/remote.json` in the project root. This allows each project to deploy to a different remote server.

```json
{
  "host": "user@server.example.com",
  "port": 22,
  "workspace": "~/.openclaw/workspace",
  "gateway_port": 18789,
  "identity_file": "~/.ssh/id_ed25519",
  "skills_dir": "~/.openclaw/workspace/skills"
}
```

**Resolution order:**
1. `.openclaw/remote.json` in current working directory (project-level)
2. `~/.openclaw/remote.json` (user-level fallback)

If neither exists, ask the user via AskUserQuestion on first deploy:
1. SSH host (e.g., `user@192.168.1.100`)
2. SSH port (default: 22)
3. Remote workspace path (default: `~/.openclaw/workspace`)
4. SSH key path (default: `~/.ssh/id_ed25519`)

Save to `.openclaw/remote.json` in the current working directory. Add `.openclaw/remote.json` to `.gitignore` (contains server info).

### Local Skill Source

Skills to deploy are discovered from the current working directory:
1. `.openclaw/skills/` — dedicated local skill development directory
2. If empty or missing, ask the user which directory contains skills

### SSH Helper

All remote commands use a shared SSH helper pattern. Read `remote.json` once per command and construct:
```bash
# Remote CLI command
ssh -p <port> -i <key> <host> "openclaw <command>"

# File sync
rsync -avz -e "ssh -p <port> -i <key>" <src> <host>:<dst>

# Port tunnel (for Gateway RPC)
ssh -p <port> -i <key> -L 18789:127.0.0.1:18789 <host> -N &
```

## Quick Overview (`/openclaw` or `/openclaw status`)

Run all three in parallel and display a unified dashboard:

```bash
openclaw gateway status --json
openclaw channels status --probe
openclaw agents list
```

Display as:
```
Gateway:  running (port 18789)
Channels: telegram ✓, discord ✓, whatsapp ✗
Agents:   main (claude-sonnet-4-6), researcher (claude-opus-4-6)
Cron:     3 active, 1 paused
Health:   all green
```

---

## Axis 1: Configure (`/openclaw configure`)

Setup and modify the OpenClaw gateway configuration. Config lives at `~/.openclaw/openclaw.json` (JSON5 format).

### Sub-commands

#### `/openclaw configure show`
Read and display the current configuration with sensitive values masked.
```bash
openclaw config file
```
Then read the file and display key sections (gateway, agents.defaults, channels, tools, session).

#### `/openclaw configure channel <channel>`
Add or update a channel connection. Supported channels: `telegram`, `discord`, `whatsapp`, `slack`, `signal`, `imessage`, `googlechat`, `mattermost`.

1. Ask the user which channel via AskUserQuestion (if not specified)
2. Guide through required credentials:
   - **Telegram**: `botToken` (from @BotFather)
   - **Discord**: `botToken` + `applicationId` (from Discord Developer Portal)
   - **WhatsApp**: requires `whatsapp-web.js` pairing or QR scan
   - **Slack**: `botToken` + `appToken` (Socket Mode)
3. Set DM policy (`pairing`, `allowlist`, `open`, `disabled`)
4. Apply via:
   ```bash
   openclaw config set "channels.<channel>.enabled" true
   openclaw config set "channels.<channel>.botToken" "<token>"
   ```
5. Verify: `openclaw channels status --probe`

#### `/openclaw configure model <provider/model>`
Set the default model for agents.
```bash
openclaw models set <provider/model>
```
Common models: `anthropic/claude-sonnet-4-6`, `anthropic/claude-opus-4-6`, `openai/gpt-4.1`, `google/gemini-2.5-pro`.

Check available models: `openclaw models list`

#### `/openclaw configure session`
Configure session scoping and reset policy.
- Scoping: `main` | `per-peer` | `per-channel-peer` | `per-account-channel-peer`
- Reset: `daily` (at hour N) | `idle` (after N minutes) | `off`
```bash
openclaw config set "session.dmScope" "per-channel-peer"
openclaw config set "session.reset.mode" "daily"
openclaw config set "session.reset.atHour" 4
```

#### `/openclaw configure tools`
Set tool access profile and restrictions.
- Profiles: `full` | `coding` | `messaging` | `minimal`
- Allow/deny specific tools
```bash
openclaw config set "tools.profile" "coding"
```

#### `/openclaw configure gateway`
Manage gateway network settings.
- Bind mode: `loopback` | `lan` | `tailnet` | `auto`
- Remote access: SSH tunnel, Tailscale Serve/Funnel
- Auth mode and token
```bash
openclaw config set "gateway.bind" "loopback"
openclaw config set "gateway.auth.mode" "token"
```

#### `/openclaw configure validate`
Validate the full configuration:
```bash
openclaw config validate
openclaw doctor --fix --yes
```

---

## Axis 2: Deploy (`/openclaw deploy`)

Create and manage agents, skills, and cron jobs.

### Sub-commands

#### `/openclaw deploy agent <name>`
Create a new agent with its own workspace.

1. Ask for agent name and purpose via AskUserQuestion
2. Create agent:
   ```bash
   openclaw agents add <name>
   ```
3. Configure the agent workspace (`~/.openclaw/agents/<name>/workspace/`):
   - Write `AGENTS.md` with the agent's system instructions
   - Write `SOUL.md` with personality definition (if needed)
   - Write `IDENTITY.md` with identity constraints
4. Set model:
   ```bash
   openclaw config set "agents.list[?].model.primary" "<model>"
   ```
5. Configure sandbox mode: `non-main` (default) | `always` | `off`
6. Bind agent to channels:
   ```bash
   openclaw agents bind <name> --channel <channel> [--peer <peer>]
   ```

#### `/openclaw deploy agent list`
List all agents with their bindings:
```bash
openclaw agents list
```

#### `/openclaw deploy skill install <slug>`
Install a skill from ClawHub:
```bash
openclaw skills search <query>
openclaw skills install <slug>
```

#### `/openclaw deploy skill create <name>`
Create a custom skill in the workspace:

1. Ask for skill name and description
2. Create `~/.openclaw/workspace/skills/<name>/SKILL.md` with YAML frontmatter:
   ```yaml
   ---
   name: <name>
   description: "<description>"
   ---
   ```
3. Write skill instructions in the body
4. Verify loading: `openclaw skills list`

#### `/openclaw deploy skill list`
```bash
openclaw skills list
```

#### `/openclaw deploy cron add`
Add a scheduled job.

1. Ask via AskUserQuestion:
   - **Schedule**: cron expression (e.g., `0 9 * * *` for daily 9am)
   - **Prompt**: what the agent should do
   - **Agent**: which agent runs it (default: `main`)
   - **Target**: channel/peer to send results to (optional)
2. Add the cron job:
   ```bash
   openclaw cron add --schedule "<cron>" --prompt "<prompt>" [--agent <id>] [--target <channel>:<peer>]
   ```
3. Verify: `openclaw cron list`

#### `/openclaw deploy cron list`
```bash
openclaw cron list
```

#### `/openclaw deploy cron manage <id>`
Enable, disable, edit, or remove a cron job:
```bash
openclaw cron enable <id>
openclaw cron disable <id>
openclaw cron edit <id> --schedule "<new>"
openclaw cron remove <id>
```

#### `/openclaw deploy workspace`
Initialize or update the agent workspace:

1. Read current workspace files (AGENTS.md, SOUL.md, MEMORY.md)
2. Ask user what to modify
3. Edit the files using Edit tool
4. Changes take effect on next session (hot reload)

#### `/openclaw deploy sync`
Sync locally developed skills to the remote OpenClaw instance.

**Local → Remote sync flow:**

1. Read `.openclaw/remote.json` (cwd) or `~/.openclaw/remote.json` (fallback). If missing, ask via AskUserQuestion and create `.openclaw/remote.json`.
2. Discover local skills to deploy from `.openclaw/skills/` in the current working directory.
3. Show the user what will be synced and ask for confirmation via AskUserQuestion:
   ```
   Skills to sync → remote (user@server):
     my-weather-bot/SKILL.md  (new)
     daily-digest/SKILL.md    (modified)
     old-skill/SKILL.md       (unchanged, skip)
   ```
4. Sync via rsync over SSH:
   ```bash
   rsync -avz --delete \
     -e "ssh -p <port> -i <key>" \
     <local-skills-dir>/ \
     <host>:<workspace>/skills/
   ```
   Use `--dry-run` first if the user wants to preview.
5. Verify on remote:
   ```bash
   ssh <host> "openclaw skills list"
   ```
6. Display sync result: new, updated, deleted counts.

#### `/openclaw deploy sync status`
Compare local vs remote skill state without modifying anything:

1. List local skills (Glob for `SKILL.md` files)
2. List remote skills: `ssh <host> "ls ~/.openclaw/workspace/skills/"`
3. Diff and display:
   ```
   Local only:   my-new-skill (not deployed yet)
   Remote only:  old-skill (not in local repo)
   Modified:     daily-digest (local newer)
   In sync:      weather-bot
   ```

#### `/openclaw deploy push <skill-name>`
Push a single skill to remote (without full sync):

1. Validate the skill locally (check SKILL.md frontmatter)
2. Copy to remote:
   ```bash
   rsync -avz -e "ssh -p <port> -i <key>" \
     <local-skill-dir>/ \
     <host>:<workspace>/skills/<skill-name>/
   ```
3. Verify: `ssh <host> "openclaw skills list"`

#### `/openclaw deploy pull <skill-name>`
Pull a skill from remote to local for editing:

1. Fetch from remote:
   ```bash
   rsync -avz -e "ssh -p <port> -i <key>" \
     <host>:<workspace>/skills/<skill-name>/ \
     <local-skills-dir>/<skill-name>/
   ```
2. Display fetched files

---

## Axis 3: Monitor (`/openclaw monitor`)

Real-time monitoring and diagnostics.

### Sub-commands

**Remote support:** All monitor commands run on the remote host via SSH when `remote.json` exists. Prefix commands with `ssh <host>` automatically.

#### `/openclaw monitor status`
Comprehensive health check:
```bash
# Local or remote (auto-detect from remote.json)
openclaw gateway status --deep --json
openclaw channels status --probe
openclaw status --deep --all
```
Display: gateway state, channel connectivity, active sessions, model availability, memory usage.

#### `/openclaw monitor logs`
Tail live logs:
```bash
openclaw logs --follow
```
Note: This is a long-running command. Run it in background or suggest the user run `! openclaw logs --follow` in their terminal.

#### `/openclaw monitor health`
Quick health ping:
```bash
openclaw health
```

#### `/openclaw monitor sessions`
Show active sessions and their state:
```bash
openclaw status --deep
```
Display: session IDs, peer info, message counts, last activity, agent assignments.

#### `/openclaw monitor cron`
Check cron job execution history:
```bash
openclaw cron runs [--limit 10]
```
Show: job ID, last run, status, duration, output summary.

#### `/openclaw monitor doctor`
Run full diagnostics and auto-fix:
```bash
openclaw doctor --fix --yes
```

#### `/openclaw monitor security`
Security audit:
```bash
openclaw security audit --deep --json
```
Display findings by severity (critical, high, medium, low, info).

---

## Axis 4: Evaluate (`/openclaw evaluate`)

Review agent performance, session quality, and memory.

**Remote support:** Evaluate commands fetch session data from the remote host via SSH (scp/rsync) for local analysis. The AI analysis runs locally using Claude — only raw data is fetched from remote.

### Sub-commands

#### `/openclaw evaluate session [session-id]`
Review a specific session's conversation quality.

1. If no session-id, show recent sessions: `openclaw status --deep`
2. Read session transcript from `~/.openclaw/sessions/` (JSONL files)
3. Analyze:
   - **Response quality**: Are answers accurate, helpful, complete?
   - **Tool usage**: Were tools used appropriately? Any unnecessary calls?
   - **Instruction adherence**: Did the agent follow AGENTS.md/SOUL.md?
   - **Error handling**: How were failures handled?
   - **Token efficiency**: Input/output token ratios, compaction frequency
4. Generate evaluation report with scores (1-5) per dimension
5. Save report to `.openclaw/evaluations/eval-{session-id}-{date}.md`

#### `/openclaw evaluate memory`
Assess memory quality and coverage.

1. Read workspace memory files:
   ```bash
   openclaw memory status
   ```
2. Read `~/.openclaw/workspace/MEMORY.md` and recent `memory/YYYY-MM-DD.md` files
3. Analyze:
   - **Coverage**: Are important topics captured?
   - **Freshness**: How recent are entries?
   - **Relevance**: Any stale or redundant entries?
   - **Structure**: Is information well-organized?
4. Suggest cleanup actions (remove stale, consolidate duplicates)

#### `/openclaw evaluate agent <name>`
Evaluate an agent's overall performance across recent sessions.

1. List recent sessions for the agent
2. Read last N session transcripts
3. Aggregate metrics:
   - Average response time
   - Tool success rate
   - User satisfaction signals (explicit feedback, re-asks, corrections)
   - Compaction frequency (high = inefficient context usage)
   - Error rate
4. Compare against AGENTS.md goals
5. Generate performance report

#### `/openclaw evaluate cron <id>`
Review cron job execution quality.

1. Get recent runs: `openclaw cron runs <id> --limit 10`
2. For each run, check:
   - Did it complete successfully?
   - Was the output useful/accurate?
   - Execution time trends
   - Any repeated failures
3. Recommend schedule adjustments if needed

#### `/openclaw evaluate compare <agent-a> <agent-b>`
Compare two agents on the same task type.

1. Find overlapping session topics between agents
2. Compare response quality, speed, tool usage
3. Recommend which agent is better suited for which tasks

---

## Workspace Files Reference

| File | Purpose | When to edit |
|------|---------|-------------|
| `AGENTS.md` | System instructions (loaded every session) | `/openclaw deploy workspace` |
| `SOUL.md` | Personality, tone, behavioral guardrails | `/openclaw deploy workspace` |
| `USER.md` | User profile and preferences | `/openclaw deploy workspace` |
| `IDENTITY.md` | Name, persona constraints | `/openclaw deploy workspace` |
| `TOOLS.md` | Tool-specific instructions | `/openclaw deploy workspace` |
| `HEARTBEAT.md` | Instructions for periodic heartbeat runs | `/openclaw deploy cron` |
| `MEMORY.md` | Long-term curated memory | `/openclaw evaluate memory` |
| `memory/YYYY-MM-DD.md` | Daily memory logs | Auto-generated |
| `skills/*/SKILL.md` | Custom skills | `/openclaw deploy skill create` |

## Configuration Quick Reference

| Setting | Path | Values |
|---------|------|--------|
| Default model | `agents.defaults.model.primary` | `anthropic/claude-sonnet-4-6` etc. |
| Session scope | `session.dmScope` | `main`, `per-peer`, `per-channel-peer` |
| Tool profile | `tools.profile` | `full`, `coding`, `messaging`, `minimal` |
| Sandbox mode | `agents.defaults.sandbox.mode` | `non-main`, `always`, `off` |
| Heartbeat | `agents.defaults.heartbeat.every` | `30m`, `1h`, `6h`, `off` |
| Compaction | `agents.defaults.compaction.enabled` | `true`, `false` |
| Gateway bind | `gateway.bind` | `loopback`, `lan`, `tailnet`, `auto` |
| DM policy | `channels.<ch>.dmPolicy` | `pairing`, `allowlist`, `open`, `disabled` |
