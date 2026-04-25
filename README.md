# claude-smart-clear

A Claude Code skill that saves recent conversation context to a file (100KB limit, text only) and copies a restore command to clipboard — so you can `/clear` and pick up right where you left off.

---

## What it does

1. Reads the current Claude Code session (`.jsonl`)
2. Strips all tool use / tool result blocks — keeps only human-readable text
3. Accumulates messages from the end until 100KB is reached
4. Saves to `~/.claude/context-archive/<timestamp>-<session>.md`
5. Copies a resume prompt to clipboard
6. You type `/clear`, paste (`Cmd+V`), hit Enter — context restored

---

## Installation

Copy `SKILL.md` (Korean) or `SKILL.en.md` (English) to your Claude Code skills directory:

```bash
# Korean version
cp SKILL.md ~/.claude/skills/smart-clear/SKILL.md

# English version
cp SKILL.en.md ~/.claude/skills/smart-clear/SKILL.md
```

Then use it in Claude Code:

```
/smart-clear
```

---

## Why 100KB?

- 100KB ≈ 25K tokens — fits comfortably in Claude's 200K context window
- Consistent "density" of context regardless of message length
- Single file, readable in one `Read` tool call

---

## Files

| File | Description |
|------|-------------|
| `SKILL.md` | Korean version |
| `SKILL.en.md` | English version |

---

## 한국어 설명

컨텍스트가 무거울 때 사용하는 Claude Code 스킬.

- 현재 세션에서 최근 메시지를 100KB 이내로 추출
- tool 출력 완전 제거, 텍스트만 보존
- `~/.claude/context-archive/`에 저장
- 복원 명령을 클립보드에 복사
- `/clear` → `Cmd+V` → Enter로 컨텍스트 복원

### 설치

```bash
cp SKILL.md ~/.claude/skills/smart-clear/SKILL.md
```

사용:

```
/smart-clear
```
