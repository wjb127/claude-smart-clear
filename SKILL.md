---
name: smart-clear
description: 최근 대화를 100KB 이내로 저장 (tool 출력 제외, 텍스트만) → 클립보드에 복원 명령 복사 → /clear 후 Cmd+V로 컨텍스트 복원
---

# smart-clear

컨텍스트가 무거울 때 사용. 최근 메시지만 살리고 파일 크기도 제한한다.

## 실행 순서

### Step 1: 최근 메시지 저장 + 클립보드 복원 명령 준비

```bash
python3 << 'PYEOF'
import os, json, glob, sys
from datetime import datetime

MAX_BYTES = 100 * 1024  # 100KB

projects_dir = os.path.expanduser("~/.claude/projects")
jsonl_files = glob.glob(f"{projects_dir}/**/*.jsonl", recursive=True)
latest = max(jsonl_files, key=os.path.getmtime)

messages = []
with open(latest, encoding="utf-8") as f:
    for line in f:
        try:
            d = json.loads(line.strip())
            msg = d.get("message", {})
            role = msg.get("role", "")
            if role not in ("user", "assistant"):
                continue
            content = msg.get("content", "")
            if isinstance(content, list):
                text_parts = []
                for c in content:
                    if isinstance(c, dict) and c.get("type") == "text":
                        text_parts.append(c.get("text", ""))
                # tool_use, tool_result 완전 제거
                content = "\n".join(text_parts)
            if content and content.strip():
                messages.append((role, content.strip()))
        except:
            continue

total = len(messages)

def build_single(role, text):
    label = "**[나]**" if role == "user" else "**[Claude]**"
    return f"{label}\n\n{text}\n\n---\n\n"

def build_body(msgs):
    return "".join(build_single(r, t) for r, t in msgs)

# 뒤에서부터 100KB 채울 때까지 메시지 추가
recent = []
size = 0
for msg in reversed(messages):
    chunk = build_single(*msg).encode("utf-8")
    if size + len(chunk) > MAX_BYTES:
        break
    recent.insert(0, msg)
    size += len(chunk)

body = build_body(recent)

archive_dir = os.path.expanduser("~/.claude/context-archive")
os.makedirs(archive_dir, exist_ok=True)
timestamp = datetime.now().strftime("%Y%m%d-%H%M%S")
session_id = os.path.basename(latest).replace(".jsonl", "")[:8]
out_path = f"{archive_dir}/{timestamp}-{session_id}.md"

file_kb = len(body.encode("utf-8")) // 1024

with open(out_path, "w", encoding="utf-8") as f:
    f.write(f"# Context Archive — {timestamp}\n\n")
    f.write(f"원본 세션: `{os.path.basename(latest)}`\n")
    f.write(f"프로젝트 폴더: `{os.path.dirname(latest)}`\n")
    f.write(f"전체 경로: `{latest}`\n")
    f.write(f"전체 메시지: {total}개 중 하단 {len(recent)}개 저장\n\n---\n\n")
    f.write(body)

import subprocess
resume_cmd = f"""아래 파일은 방금 전까지의 대화 기록이야. 읽고 이 내용이 우리의 기존 대화 컨텍스트라고 인식한 뒤 이어서 진행해줘.

파일 경로: {out_path}"""
subprocess.run(["pbcopy"], input=resume_cmd.encode(), check=True)

print(f"저장 완료: {out_path}")
print(f"메시지: {total}개 중 최근 {len(recent)}개 보존 ({file_kb}KB)")
print()
print("─" * 40)
print("다음 단계:")
print("1. /clear 입력")
print("2. Cmd+V → Enter")
print("─" * 40)
PYEOF
```

### Step 2: 결과 보고

저장 경로, 메시지 수, 파일 크기 출력 후 유저에게 안내:

> 저장 완료. 클립보드에 복원 명령 복사됨.
> `/clear` 치고 `Cmd+V` → Enter 하면 컨텍스트 복원됨.
