# agent-window

A skill for Claude Code. It builds one HTML page from a session log that shows what the agent did in the session: what it was asked, how each turn ended, and what happened between the request and the result.

The page is static: no server, no dependencies, opens in a browser, light and dark theme. The page interface is in Russian.

## Install

You need Node 18+ and Claude Code.

```bash
git clone https://github.com/efshchogolev/agent-window.git ~/.claude/skills/agent-window
```

The skill appears in all projects from the next Claude Code session. To update:

```bash
git -C ~/.claude/skills/agent-window pull
```

## Usage

In a Claude Code session, ask "build the agent window for this session" or "show me what you did this session". The agent runs the script and opens the page.

You can also run the script yourself:

```bash
node ~/.claude/skills/agent-window/scripts/build-window.mjs
```

| Option | What it does |
|---|---|
| no options | takes the log of the current session (`CLAUDE_CODE_SESSION_ID`), otherwise the newest log of the current folder's project |
| `--session <id or path to .jsonl>` | another session; logs are in `~/.claude/projects/<project folder>/<id>.jsonl` |
| `--out <file.html>` | where to write the page; default is `~/.claude/agent-window/<id>.html` |
| `--no-summary` | do not call the model: long requests and results are shown in full, and there is no session summary |

## What is on the page

The unit of the window is a **turn**: a request and all the agent's work until it stops.

At the top of the page:

- a session summary in 3–6 points: what task was worked on, what was done, what is still open;
- a link to the raw log;
- numbers and environment: duration, number of turns, context compactions, added and removed lines, subagents, model, working folder, repository branch;
- tools and external calls, separately: the count and the most frequent one; the rest expand, sorted by frequency.

Anything that did not happen in the session is not shown.

The turn feed is collapsed into one block, "Ходы N" (turns), and each turn inside it is collapsed too. A collapsed turn shows who started it, a row of numbers, the start of the request and a short result. An expanded turn shows:

- who started the turn: the user, a background task or another session;
- the row of numbers: tools, external calls, files and lines, subagents, problems, context compactions, user corrections, working time;
- the request (a long one is shortened; the original expands next to it);
- context compaction: after which tool call it happened and how much the context shrank;
- the result of the turn: the agent's last message (a long one is shortened; the original expands next to it).

Hidden until expanded:

- changed files line by line, as a diff;
- every tool call with its full input and result; external calls (MCP, web) apart from ordinary tools;
- errors, permission denials, interruptions, user messages sent while the agent was working;
- subagents: the task and the report;
- the agent's intermediate messages and service events.

## Where a model is used

Only in three places, and each is labelled on the page:

1. shortening a request longer than 600 characters;
2. shortening a turn result longer than 1500 characters;
3. the session summary, built from the original requests and turn results.

The call goes through `claude -p --model haiku`, under your Claude Code subscription. Results are saved in `<page>.summaries.json`, so rebuilding the page does not call the model again. If the model is unavailable, the text is shown in full.

Everything else on the page comes from the log without a model.

## What the window does not do

- It does not change the log and adds nothing of its own, except the labelled model text.
- It does not show a record it could not recognise: a note stands in its place, saying the record could not be shown because the format changed. The lists of known record types are at the top of the script.
- It does not show the steps inside a subagent: only the task, the number of calls and the report.
- It does not show sessions of the regular Claude chat: only Claude Code logs.

## Be careful with the page

The HTML holds the whole session: requests, images, file contents, command output. Sending the page is the same as sending the log. Look through it yourself before you show it to anyone.

## Limitations

- The Claude Code log format is not documented and changes. The script was tested on Claude Code 2.1.353, macOS, Node 20; it has not been run on Windows or Linux.
- Tested on two long sessions (30–50 turns each, up to 700 tool calls). The page for such a session is 4–8 MB.
- Markdown in the agent's messages is not rendered; the text is shown as is.

## Contents

- `SKILL.md` — instructions for the agent: when and how to build the window, and which rules must not be broken when the script is edited.
- `scripts/build-window.mjs` — the script itself, Node with no dependencies.

Author: Efim Shchegolev.
