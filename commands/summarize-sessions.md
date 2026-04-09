# Summarize Claude Sessions

Summarize all Claude Code sessions for this project since the date provided by the user argument: $ARGUMENTS (default: "last thursday"). Focus on fixes and new functionality introduced.

## Instructions

1. Run the Python script below to extract all user prompts AND assistant text responses from every session file (including subagent sessions) with messages timestamped since the target date. Only messages within the date range are included — older messages from long-running sessions are excluded.

2. The script outputs a structured dump of every session: date, all user prompts, and all assistant text blocks (tool calls are excluded — just the conversational text).

3. After reading the script output, write a **concise summary** organized by topic area (e.g., bug fixes, new features, improvements, refactoring, etc.). For each area list:
   - **Fixes**: bugs that were investigated and resolved
   - **New functionality**: features or behaviors that were added
   - **Improvements**: UX, performance, or code quality enhancements

4. Skip sessions that are only about exploring/reading code with no resulting changes, or sessions that are just deploy/merge operations with no substantive work.

## Script

Run this bash command, replacing DATE_CUTOFF with the resolved date from the user's argument (ISO format, e.g. 2026-02-27):

```bash
python3 << 'PYEOF'
import json, os, sys
from datetime import datetime
from pathlib import Path

DATE_CUTOFF = "$ARGUMENTS"  # User provides this, e.g. "2026-02-27" or "last thursday"

# Resolve relative dates
import subprocess
try:
    result = subprocess.run(['date', '-j', '-v', '-0d', '-f', '%Y-%m-%d', DATE_CUTOFF, '+%s'], capture_output=True, text=True)
    if result.returncode != 0:
        raise ValueError("not a date")
    cutoff_ts = int(result.stdout.strip())
except:
    # Try parsing as ISO date
    try:
        cutoff_ts = int(datetime.fromisoformat(DATE_CUTOFF).timestamp())
    except:
        # Default: 7 days ago
        cutoff_ts = int(datetime.now().timestamp()) - 7*86400
        print(f"Could not parse date '{DATE_CUTOFF}', using 7 days ago", file=sys.stderr)

cutoff_dt = datetime.fromtimestamp(cutoff_ts)
print(f"=== Sessions since {cutoff_dt.strftime('%Y-%m-%d')} ===\n")

# Auto-detect session directory from current working directory
cwd = os.getcwd()
encoded = cwd.replace('/', '-')
sessions_dir = Path(os.path.expanduser(f"~/.claude/projects/{encoded}"))

if not sessions_dir.exists():
    print(f"ERROR: Session directory not found: {sessions_dir}", file=sys.stderr)
    print(f"Make sure you're running this from a project that has Claude Code sessions.", file=sys.stderr)
    sys.exit(1)

# Scan ALL session files, but only include messages with timestamps >= cutoff.
cutoff_iso = cutoff_dt.strftime('%Y-%m-%dT00:00:00')

session_results = []
for fpath in sessions_dir.glob("*.jsonl"):
    # Quick check: skip files last modified before the cutoff
    if fpath.stat().st_mtime < cutoff_ts:
        continue

    sid = fpath.stem
    user_msgs = []
    assistant_texts = []
    first_match_ts = None

    try:
        with open(fpath) as fp:
            for line in fp:
                try:
                    obj = json.loads(line)
                except json.JSONDecodeError:
                    continue

                # Filter by per-message timestamp
                line_ts = obj.get('timestamp', '')
                if line_ts < cutoff_iso:
                    continue

                if first_match_ts is None:
                    first_match_ts = line_ts

                msg = obj.get('message', {})
                role = msg.get('role', '')
                content = msg.get('content', '')

                if role == 'user':
                    if isinstance(content, str):
                        text = content.strip()
                        if text and not text.startswith('<system-reminder>') and not text.startswith('<command-name>'):
                            user_msgs.append(text[:500])
                    elif isinstance(content, list):
                        for block in content:
                            if block.get('type') == 'text':
                                text = block['text'].strip()
                                if text and not text.startswith('<system-reminder>') and not text.startswith('<command-name>'):
                                    user_msgs.append(text[:500])

                elif role == 'assistant':
                    if isinstance(content, list):
                        for block in content:
                            if block.get('type') == 'text':
                                text = block['text'].strip()
                                if text:
                                    assistant_texts.append(text[:400])
    except Exception as e:
        continue

    if not user_msgs and not assistant_texts:
        continue

    session_results.append((first_match_ts or '', sid, user_msgs, assistant_texts))

# Sort by first matching message timestamp
session_results.sort(key=lambda x: x[0])

for first_ts, sid, user_msgs, assistant_texts in session_results:
    try:
        session_date = datetime.fromisoformat(first_ts.replace('Z', '+00:00')).strftime('%Y-%m-%d %H:%M')
    except:
        session_date = first_ts[:16]

    print(f"--- SESSION {sid[:12]}... | {session_date} ---")
    print(f"User prompts ({len(user_msgs)}):")
    for i, m in enumerate(user_msgs):
        clean = m.split('<system-reminder>')[0].strip()
        if clean:
            print(f"  [{i}] {clean[:400]}")
    print(f"Assistant responses ({len(assistant_texts)}):")
    for t in assistant_texts:
        print(f"  > {t[:300]}")
    print()

print(f"=== Total: {len(session_results)} sessions with activity in range ===")
PYEOF
```

Read the full output, then produce the organized summary as described above.
