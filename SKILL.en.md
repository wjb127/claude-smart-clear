---
name: smart-clear
description: Save recent conversation up to 100KB (text only, no tool output) → copy restore command to clipboard → restore context after /clear + Cmd+V
---

# smart-clear

Use when context gets too heavy. Keeps only recent messages within a size limit.

## Execution Steps

### Step 1: Save recent messages + prepare clipboard restore command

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
                # strip tool_use and tool_result entirely
                content = "\n".join(text_parts)
            if content and content.strip():
                messages.append((role, content.strip()))
        except:
            continue

total = len(messages)

def build_single(role, text):
    label = "**[User]**" if role == "user" else "**[Claude]**"
    return f"{label}\n\n{text}\n\n---\n\n"

def build_body(msgs):
    return "".join(build_single(r, t) for r, t in msgs)

# accumulate from the end until 100KB is reached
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
    f.write(f"Original session: `{os.path.basename(latest)}`\n")
    f.write(f"Project folder: `{os.path.dirname(latest)}`\n")
    f.write(f"Full path: `{latest}`\n")
    f.write(f"Total messages: saved last {len(recent)} of {total}\n\n---\n\n")
    f.write(body)

import subprocess
resume_cmd = f"""The file below is the conversation history from the previous session. Read it and treat it as our existing conversation context, then continue from where we left off.

File path: {out_path}"""
subprocess.run(["pbcopy"], input=resume_cmd.encode(), check=True)

print(f"Saved: {out_path}")
print(f"Messages: kept last {len(recent)} of {total} ({file_kb}KB)")
print()
print("─" * 40)
print("Next steps:")
print("1. Type /clear")
print("2. Cmd+V → Enter")
print("─" * 40)
PYEOF
```

### Step 2: Report result

Print save path, message count, file size, and guide the user:

> Saved. Restore command copied to clipboard.
> Type `/clear`, then `Cmd+V` → Enter to restore context.
