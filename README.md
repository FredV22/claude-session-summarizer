# Claude Code Session Summarizer

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) slash command that summarizes all your Claude Code sessions for a project within a given date range. Useful for standup notes, weekly reports, or catching up on what happened while you were away.

## What it does

`/summarize-sessions` scans your local Claude Code session files, extracts all user prompts and assistant responses within the specified date range, and produces a concise summary organized by topic area (bug fixes, new features, improvements, etc.).

- Automatically detects the current project's session directory
- Filters by per-message timestamp (not file modification time), so long-running sessions are handled correctly
- Skips tool calls — only includes conversational text
- Skips sessions with no substantive work (pure exploration, deploys, etc.)

## Installation

### Per-project (recommended for teams)

Copy the command file into your project's `.claude/commands/` directory:

```bash
# From your project root
mkdir -p .claude/commands
cp commands/summarize-sessions.md .claude/commands/

# Commit it so your team gets it too
git add .claude/commands/summarize-sessions.md
git commit -m "Add session summarizer command for Claude Code"
```

### User-level (available in all your projects)

```bash
mkdir -p ~/.claude/commands
cp commands/summarize-sessions.md ~/.claude/commands/
```

## Usage

Inside a Claude Code session, run:

```
/summarize-sessions 2026-04-01
```

Or with relative-style dates:

```
/summarize-sessions last thursday
```

If no date is provided, it defaults to 7 days ago.

## Output

The command produces a summary like:

```
## Forums
- **Fix**: Thread voting race condition causing duplicate votes
- **New**: Moderation assignment workflow with eligible moderator lookup

## Wiki
- **Improvement**: Table of contents auto-generation for long articles
- **Fix**: Broken internal links between wiki articles

## Build/Deploy
- **Fix**: Stylelint violations blocking Vercel deploys
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Python 3 (used by the extraction script — available by default on macOS and most Linux distros)
- macOS `date` command for relative date parsing (falls back to Python `datetime` on Linux)

## How it works

1. Encodes the current working directory path the same way Claude Code does to locate the session directory (`~/.claude/projects/<encoded-path>/`)
2. Scans all `.jsonl` session files, filtering messages by timestamp
3. Extracts user prompts and assistant text responses (tool calls are excluded)
4. Hands the raw session data to Claude for summarization

## License

MIT
