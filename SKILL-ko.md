---
name: openclaw
description: "This skill should be used when the user asks to 'openclaw', 'open claw', 'gateway', '게이트웨이', 'manage agents', 'deploy agent', 'claw status', 'monitor claw', 'evaluate agent', 'cron job', 'add channel', '에이전트 배포', '크론 추가', '채널 관리', or wants to manage an OpenClaw self-hosted AI gateway — configuring agents, channels, skills, cron jobs, monitoring health, and evaluating session quality."
version: 0.1.0
user-invocable: true
---

# OpenClaw 관리 스킬

셀프호스팅 AI 게이트웨이 OpenClaw를 관리합니다. 4개의 직교 축: **Configure**(설정), **Deploy**(배포), **Monitor**(감시), **Evaluate**(평가). 각 축은 독립적으로 — 선행 순서 없이 아무 하위 명령이나 사용할 수 있습니다.

## 트리거

- `/openclaw` 또는 `/openclaw status` — 빠른 개요 (게이트웨이 + 채널 + 에이전트)
- `/openclaw configure` — 설정 및 구성
- `/openclaw deploy` — 에이전트, 스킬, 크론 관리
- `/openclaw monitor` — 실시간 모니터링 및 헬스 체크
- `/openclaw evaluate` — 세션 리뷰 및 품질 평가

## 허용 도구

Read, Write, Edit, Bash, Glob, Grep, WebFetch, AskUserQuestion

## 사전 요구사항

OpenClaw CLI가 로컬에 설치되어 있거나 (로컬 관리), 원격 호스트에 SSH 접속이 가능해야 합니다 (원격 배포). 확인:
```bash
openclaw --version        # 로컬
ssh <remote> "openclaw --version"  # 원격
```

설치되지 않은 경우 안내:
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
```

## 원격 연결

이 스킬은 **로컬 개발 → 원격 배포** 워크플로우를 지원합니다. 스킬을 이 레포에서 작성하고 테스트한 후, 원격 OpenClaw 게이트웨이에 배포합니다.

### 연결 설정

원격 연결 정보는 **현재 워킹 디렉토리** 기준 `.openclaw/remote.json`에 저장됩니다. 프로젝트마다 다른 원격 서버에 배포할 수 있습니다.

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

**해석 순서:**
1. 현재 워킹 디렉토리의 `.openclaw/remote.json` (프로젝트 레벨)
2. `~/.openclaw/remote.json` (사용자 레벨 폴백)

둘 다 없으면 첫 배포 시 AskUserQuestion으로 확인:
1. SSH 호스트 (예: `user@192.168.1.100`)
2. SSH 포트 (기본: 22)
3. 원격 워크스페이스 경로 (기본: `~/.openclaw/workspace`)
4. SSH 키 경로 (기본: `~/.ssh/id_ed25519`)

`.openclaw/remote.json`에 저장합니다. `.gitignore`에 `.openclaw/remote.json` 추가 (서버 정보 포함).

### 로컬 스킬 소스

배포할 스킬은 현재 워킹 디렉토리에서 탐색:
1. `.openclaw/skills/` — 로컬 스킬 개발 전용 디렉토리
2. 비어있거나 없으면 사용자에게 스킬 디렉토리 확인

### SSH 헬퍼

모든 원격 명령은 공통 SSH 헬퍼 패턴을 사용합니다. `remote.json`을 읽고 구성:
```bash
# 원격 CLI 명령
ssh -p <port> -i <key> <host> "openclaw <command>"

# 파일 동기화
rsync -avz -e "ssh -p <port> -i <key>" <src> <host>:<dst>

# 포트 터널 (Gateway RPC용)
ssh -p <port> -i <key> -L 18789:127.0.0.1:18789 <host> -N &
```

## 빠른 개요 (`/openclaw` 또는 `/openclaw status`)

세 가지를 병렬로 실행하고 통합 대시보드로 표시:

```bash
openclaw gateway status --json
openclaw channels status --probe
openclaw agents list
```

표시 형식:
```
Gateway:  running (port 18789)
Channels: telegram ✓, discord ✓, whatsapp ✗
Agents:   main (claude-sonnet-4-6), researcher (claude-opus-4-6)
Cron:     3 active, 1 paused
Health:   all green
```

---

## 축 1: Configure (`/openclaw configure`)

OpenClaw 게이트웨이 설정을 구성하고 수정합니다. 설정 파일: `~/.openclaw/openclaw.json` (JSON5 형식).

### 하위 명령

#### `/openclaw configure show`
현재 설정을 민감 값을 마스킹하여 표시합니다.
```bash
openclaw config file
```
파일을 읽고 주요 섹션(gateway, agents.defaults, channels, tools, session)을 표시합니다.

#### `/openclaw configure channel <channel>`
채널 연결을 추가하거나 업데이트합니다. 지원 채널: `telegram`, `discord`, `whatsapp`, `slack`, `signal`, `imessage`, `googlechat`, `mattermost`.

1. 지정되지 않은 경우 AskUserQuestion으로 채널 선택
2. 필수 자격증명 안내:
   - **Telegram**: `botToken` (@BotFather에서 발급)
   - **Discord**: `botToken` + `applicationId` (Discord Developer Portal)
   - **WhatsApp**: `whatsapp-web.js` 페어링 또는 QR 스캔 필요
   - **Slack**: `botToken` + `appToken` (Socket Mode)
3. DM 정책 설정 (`pairing`, `allowlist`, `open`, `disabled`)
4. 적용:
   ```bash
   openclaw config set "channels.<channel>.enabled" true
   openclaw config set "channels.<channel>.botToken" "<token>"
   ```
5. 확인: `openclaw channels status --probe`

#### `/openclaw configure model <provider/model>`
에이전트의 기본 모델 설정.
```bash
openclaw models set <provider/model>
```
주요 모델: `anthropic/claude-sonnet-4-6`, `anthropic/claude-opus-4-6`, `openai/gpt-4.1`, `google/gemini-2.5-pro`.

사용 가능 모델 확인: `openclaw models list`

#### `/openclaw configure session`
세션 범위와 리셋 정책 설정.
- 범위: `main` | `per-peer` | `per-channel-peer` | `per-account-channel-peer`
- 리셋: `daily` (N시에) | `idle` (N분 후) | `off`
```bash
openclaw config set "session.dmScope" "per-channel-peer"
openclaw config set "session.reset.mode" "daily"
openclaw config set "session.reset.atHour" 4
```

#### `/openclaw configure tools`
도구 접근 프로필과 제한 설정.
- 프로필: `full` | `coding` | `messaging` | `minimal`
- 특정 도구 허용/거부
```bash
openclaw config set "tools.profile" "coding"
```

#### `/openclaw configure gateway`
게이트웨이 네트워크 설정 관리.
- 바인드 모드: `loopback` | `lan` | `tailnet` | `auto`
- 원격 접근: SSH 터널, Tailscale Serve/Funnel
- 인증 모드 및 토큰
```bash
openclaw config set "gateway.bind" "loopback"
openclaw config set "gateway.auth.mode" "token"
```

#### `/openclaw configure validate`
전체 설정 검증:
```bash
openclaw config validate
openclaw doctor --fix --yes
```

---

## 축 2: Deploy (`/openclaw deploy`)

에이전트, 스킬, 크론 작업을 생성하고 관리합니다.

### 하위 명령

#### `/openclaw deploy agent <name>`
자체 워크스페이스를 가진 새 에이전트 생성.

1. AskUserQuestion으로 에이전트 이름과 목적 확인
2. 에이전트 생성:
   ```bash
   openclaw agents add <name>
   ```
3. 에이전트 워크스페이스 구성 (`~/.openclaw/agents/<name>/workspace/`):
   - `AGENTS.md`에 시스템 지시사항 작성
   - `SOUL.md`에 성격 정의 작성 (필요시)
   - `IDENTITY.md`에 정체성 제약 작성
4. 모델 설정:
   ```bash
   openclaw config set "agents.list[?].model.primary" "<model>"
   ```
5. 샌드박스 모드 구성: `non-main` (기본) | `always` | `off`
6. 채널에 에이전트 바인딩:
   ```bash
   openclaw agents bind <name> --channel <channel> [--peer <peer>]
   ```

#### `/openclaw deploy agent list`
모든 에이전트와 바인딩 목록:
```bash
openclaw agents list
```

#### `/openclaw deploy skill install <slug>`
ClawHub에서 스킬 설치:
```bash
openclaw skills search <query>
openclaw skills install <slug>
```

#### `/openclaw deploy skill create <name>`
워크스페이스에 커스텀 스킬 생성:

1. 스킬 이름과 설명 요청
2. `~/.openclaw/workspace/skills/<name>/SKILL.md` 생성 (YAML frontmatter 포함):
   ```yaml
   ---
   name: <name>
   description: "<description>"
   ---
   ```
3. 본문에 스킬 지시사항 작성
4. 로딩 확인: `openclaw skills list`

#### `/openclaw deploy skill list`
```bash
openclaw skills list
```

#### `/openclaw deploy cron add`
예약 작업 추가.

1. AskUserQuestion으로 확인:
   - **스케줄**: cron 표현식 (예: `0 9 * * *` — 매일 오전 9시)
   - **프롬프트**: 에이전트가 수행할 작업
   - **에이전트**: 실행할 에이전트 (기본: `main`)
   - **대상**: 결과를 보낼 채널/피어 (선택)
2. 크론 작업 추가:
   ```bash
   openclaw cron add --schedule "<cron>" --prompt "<prompt>" [--agent <id>] [--target <channel>:<peer>]
   ```
3. 확인: `openclaw cron list`

#### `/openclaw deploy cron list`
```bash
openclaw cron list
```

#### `/openclaw deploy cron manage <id>`
크론 작업 활성화, 비활성화, 편집 또는 제거:
```bash
openclaw cron enable <id>
openclaw cron disable <id>
openclaw cron edit <id> --schedule "<new>"
openclaw cron remove <id>
```

#### `/openclaw deploy workspace`
에이전트 워크스페이스 초기화 또는 업데이트:

1. 현재 워크스페이스 파일 읽기 (AGENTS.md, SOUL.md, MEMORY.md)
2. 수정 사항 사용자에게 확인
3. Edit 도구로 파일 수정
4. 변경 사항은 다음 세션에서 적용 (핫 리로드)

#### `/openclaw deploy sync`
로컬에서 개발한 스킬을 원격 OpenClaw 인스턴스에 동기화.

**로컬 → 원격 동기화 흐름:**

1. `.openclaw/remote.json` (cwd) 또는 `~/.openclaw/remote.json` (폴백) 읽기. 없으면 AskUserQuestion으로 확인 후 `.openclaw/remote.json` 생성.
2. 현재 워킹 디렉토리의 `.openclaw/skills/`에서 배포할 스킬 탐색.
3. 동기화 대상을 사용자에게 보여주고 AskUserQuestion으로 확인:
   ```
   원격(user@server)에 동기화할 스킬:
     my-weather-bot/SKILL.md  (신규)
     daily-digest/SKILL.md    (수정됨)
     old-skill/SKILL.md       (변경없음, 건너뜀)
   ```
4. rsync로 SSH 동기화:
   ```bash
   rsync -avz --delete \
     -e "ssh -p <port> -i <key>" \
     <local-skills-dir>/ \
     <host>:<workspace>/skills/
   ```
   미리보기 원하면 `--dry-run` 먼저 실행.
5. 원격 확인:
   ```bash
   ssh <host> "openclaw skills list"
   ```
6. 동기화 결과 표시: 신규, 업데이트, 삭제 건수.

#### `/openclaw deploy sync status`
로컬 vs 원격 스킬 상태 비교 (변경 없음):

1. 로컬 스킬 목록 (SKILL.md 파일 Glob)
2. 원격 스킬 목록: `ssh <host> "ls ~/.openclaw/workspace/skills/"`
3. 차이 표시:
   ```
   로컬만:    my-new-skill (아직 미배포)
   원격만:    old-skill (로컬 레포에 없음)
   수정됨:    daily-digest (로컬이 더 최신)
   동기화됨:  weather-bot
   ```

#### `/openclaw deploy push <skill-name>`
단일 스킬을 원격에 푸시 (전체 동기화 없이):

1. 로컬에서 스킬 검증 (SKILL.md frontmatter 확인)
2. 원격 복사:
   ```bash
   rsync -avz -e "ssh -p <port> -i <key>" \
     <local-skill-dir>/ \
     <host>:<workspace>/skills/<skill-name>/
   ```
3. 확인: `ssh <host> "openclaw skills list"`

#### `/openclaw deploy pull <skill-name>`
원격 스킬을 로컬로 가져와 편집:

1. 원격에서 가져오기:
   ```bash
   rsync -avz -e "ssh -p <port> -i <key>" \
     <host>:<workspace>/skills/<skill-name>/ \
     <local-skills-dir>/<skill-name>/
   ```
2. 가져온 파일 표시

---

## 축 3: Monitor (`/openclaw monitor`)

실시간 모니터링 및 진단.

**원격 지원:** `remote.json`이 존재하면 모든 모니터 명령은 SSH를 통해 원격 호스트에서 실행됩니다.

### 하위 명령

#### `/openclaw monitor status`
종합 헬스 체크:
```bash
openclaw gateway status --deep --json
openclaw channels status --probe
openclaw status --deep --all
```
표시: 게이트웨이 상태, 채널 연결성, 활성 세션, 모델 가용성, 메모리 사용량.

#### `/openclaw monitor logs`
실시간 로그 확인:
```bash
openclaw logs --follow
```
참고: 장시간 실행 명령입니다. 백그라운드에서 실행하거나 `! openclaw logs --follow`로 터미널에서 실행하도록 안내합니다.

#### `/openclaw monitor health`
빠른 헬스 확인:
```bash
openclaw health
```

#### `/openclaw monitor sessions`
활성 세션과 상태 표시:
```bash
openclaw status --deep
```
표시: 세션 ID, 피어 정보, 메시지 수, 마지막 활동, 에이전트 할당.

#### `/openclaw monitor cron`
크론 작업 실행 이력 확인:
```bash
openclaw cron runs [--limit 10]
```
표시: 작업 ID, 마지막 실행, 상태, 소요시간, 출력 요약.

#### `/openclaw monitor doctor`
전체 진단 및 자동 수정:
```bash
openclaw doctor --fix --yes
```

#### `/openclaw monitor security`
보안 감사:
```bash
openclaw security audit --deep --json
```
심각도별 결과 표시 (critical, high, medium, low, info).

---

## 축 4: Evaluate (`/openclaw evaluate`)

에이전트 성능, 세션 품질, 메모리를 검토합니다.

**원격 지원:** 평가 명령은 SSH(scp/rsync)로 원격 호스트에서 세션 데이터를 가져와 로컬에서 분석합니다. AI 분석은 로컬 Claude에서 실행 — 원시 데이터만 원격에서 가져옵니다.

### 하위 명령

#### `/openclaw evaluate session [session-id]`
특정 세션의 대화 품질을 검토합니다.

1. session-id가 없으면 최근 세션 표시: `openclaw status --deep`
2. `~/.openclaw/sessions/`에서 세션 기록 읽기 (JSONL 파일)
3. 분석:
   - **응답 품질**: 답변이 정확하고, 도움이 되며, 완전한가?
   - **도구 사용**: 도구가 적절히 사용되었는가? 불필요한 호출은?
   - **지시 준수**: AGENTS.md/SOUL.md를 따랐는가?
   - **오류 처리**: 실패가 어떻게 처리되었는가?
   - **토큰 효율**: 입출력 토큰 비율, 압축 빈도
4. 차원별 점수(1-5)로 평가 보고서 생성
5. `.openclaw/evaluations/eval-{session-id}-{date}.md`에 보고서 저장

#### `/openclaw evaluate memory`
메모리 품질과 커버리지 평가.

1. 워크스페이스 메모리 파일 읽기:
   ```bash
   openclaw memory status
   ```
2. `~/.openclaw/workspace/MEMORY.md`와 최근 `memory/YYYY-MM-DD.md` 파일 읽기
3. 분석:
   - **커버리지**: 중요 주제가 기록되었는가?
   - **최신성**: 항목이 얼마나 최근인가?
   - **관련성**: 오래되거나 중복된 항목이 있는가?
   - **구조**: 정보가 잘 정리되어 있는가?
4. 정리 조치 제안 (오래된 것 삭제, 중복 통합)

#### `/openclaw evaluate agent <name>`
최근 세션에 걸쳐 에이전트의 전반적 성능을 평가합니다.

1. 에이전트의 최근 세션 목록 확인
2. 최근 N개 세션 기록 읽기
3. 지표 집계:
   - 평균 응답 시간
   - 도구 성공률
   - 사용자 만족 신호 (명시적 피드백, 재질문, 수정)
   - 압축 빈도 (높으면 = 비효율적 컨텍스트 사용)
   - 오류율
4. AGENTS.md 목표와 비교
5. 성능 보고서 생성

#### `/openclaw evaluate cron <id>`
크론 작업 실행 품질 검토.

1. 최근 실행 확인: `openclaw cron runs <id> --limit 10`
2. 각 실행별 확인:
   - 성공적으로 완료되었는가?
   - 출력이 유용하고 정확했는가?
   - 실행 시간 추이
   - 반복 실패 여부
3. 필요시 스케줄 조정 권장

#### `/openclaw evaluate compare <agent-a> <agent-b>`
동일 작업 유형에서 두 에이전트 비교.

1. 에이전트 간 겹치는 세션 주제 찾기
2. 응답 품질, 속도, 도구 사용 비교
3. 어떤 에이전트가 어떤 작업에 더 적합한지 권장

---

## 워크스페이스 파일 참조

| 파일 | 목적 | 편집 시점 |
|------|------|----------|
| `AGENTS.md` | 시스템 지시사항 (매 세션 로드) | `/openclaw deploy workspace` |
| `SOUL.md` | 성격, 톤, 행동 가이드라인 | `/openclaw deploy workspace` |
| `USER.md` | 사용자 프로필 및 선호도 | `/openclaw deploy workspace` |
| `IDENTITY.md` | 이름, 페르소나 제약 | `/openclaw deploy workspace` |
| `TOOLS.md` | 도구별 지시사항 | `/openclaw deploy workspace` |
| `HEARTBEAT.md` | 주기적 하트비트 실행 지시 | `/openclaw deploy cron` |
| `MEMORY.md` | 장기 큐레이션 메모리 | `/openclaw evaluate memory` |
| `memory/YYYY-MM-DD.md` | 일일 메모리 로그 | 자동 생성 |
| `skills/*/SKILL.md` | 커스텀 스킬 | `/openclaw deploy skill create` |

## 설정 빠른 참조

| 설정 | 경로 | 값 |
|------|------|-----|
| 기본 모델 | `agents.defaults.model.primary` | `anthropic/claude-sonnet-4-6` 등 |
| 세션 범위 | `session.dmScope` | `main`, `per-peer`, `per-channel-peer` |
| 도구 프로필 | `tools.profile` | `full`, `coding`, `messaging`, `minimal` |
| 샌드박스 모드 | `agents.defaults.sandbox.mode` | `non-main`, `always`, `off` |
| 하트비트 | `agents.defaults.heartbeat.every` | `30m`, `1h`, `6h`, `off` |
| 압축 | `agents.defaults.compaction.enabled` | `true`, `false` |
| 게이트웨이 바인드 | `gateway.bind` | `loopback`, `lan`, `tailnet`, `auto` |
| DM 정책 | `channels.<ch>.dmPolicy` | `pairing`, `allowlist`, `open`, `disabled` |
