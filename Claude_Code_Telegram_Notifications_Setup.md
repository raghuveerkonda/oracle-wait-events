# Claude Code → Telegram Notifications: Full Setup Guide

This guide walks you through configuring Claude Code on your desktop so that it
sends you Telegram messages whenever:

- Claude finishes a turn (i.e. a task update / "I'm done with this step")
- Claude needs your attention (idle waiting for input, asking for permission)
- (Optional) A session starts or stops

It uses Claude Code's built-in **hooks** system. No extra software is needed
beyond `curl` and `jq`, both of which ship on macOS and most Linux distros.

---

## Prerequisites

- Claude Code installed on your desktop (Mac, Windows, or Linux)
- A Telegram account
- `curl` and `jq` on your `PATH`
  - macOS: `brew install jq` (curl is pre-installed)
  - Ubuntu/Debian: `sudo apt install curl jq`
  - Windows: install via WSL, or use Git Bash + scoop/choco for jq

Verify both are available:

```bash
curl --version
jq --version
```

---

## Step 1 — Create a Telegram Bot

1. Open Telegram and search for **`@BotFather`**.
2. Send `/newbot` and follow the prompts:
   - Choose a display name (e.g. `Claude Desktop Notifier`)
   - Choose a username ending in `bot` (e.g. `claude_desktop_notifier_bot`)
3. BotFather will reply with an **HTTP API token** that looks like
   `123456789:ABCdefGhIJKlmNoPQRstuVWxyZ`.
   **Save this token** — you will need it later.

> Treat the token like a password. Anyone with it can send messages as your bot.

---

## Step 2 — Get Your Chat ID

A "chat ID" is the destination Telegram should deliver messages to. To get yours:

1. Search for the bot you just created and send it **any message** (e.g. "hi").
   This is required — Telegram won't let a bot message you first.
2. In a browser, open:

   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```

   Replace `<TOKEN>` with your bot token.
3. In the JSON response, find:

   ```json
   "chat": { "id": 987654321, ... }
   ```

   That number is your **chat ID**. Save it.

Quick sanity check — send yourself a test message:

```bash
curl -s -X POST "https://api.telegram.org/bot<TOKEN>/sendMessage" \
  -d chat_id=<CHAT_ID> \
  --data-urlencode "text=Hello from my bot"
```

You should receive "Hello from my bot" in Telegram within a second or two.

---

## Step 3 — Store Secrets Safely

Rather than hard-coding the token into your Claude config, export it as an
environment variable so it's easy to rotate and not checked into source control.

Add these lines to your shell profile (`~/.zshrc`, `~/.bashrc`, or
`~/.config/fish/config.fish` as appropriate):

```bash
export TELEGRAM_BOT_TOKEN="123456789:ABCdefGhIJKlmNoPQRstuVWxyZ"
export TELEGRAM_CHAT_ID="987654321"
```

Reload your shell (`source ~/.zshrc` or open a new terminal) and confirm:

```bash
echo "$TELEGRAM_BOT_TOKEN"
echo "$TELEGRAM_CHAT_ID"
```

---

## Step 4 — Create a Notifier Script

Put the actual notification logic in a script so the hook config stays simple
and the script is easy to edit/debug.

Create `~/.claude/scripts/telegram-notify.sh`:

```bash
mkdir -p ~/.claude/scripts
```

Then write the file (`~/.claude/scripts/telegram-notify.sh`) with this content:

```bash
#!/usr/bin/env bash
# Reads a hook event JSON payload on stdin and posts a Telegram message.
# Usage: invoked by Claude Code hooks; not run by hand.

set -euo pipefail

: "${TELEGRAM_BOT_TOKEN:?TELEGRAM_BOT_TOKEN is not set}"
: "${TELEGRAM_CHAT_ID:?TELEGRAM_CHAT_ID is not set}"

EVENT_KIND="${1:-event}"          # passed in by the hook (Stop, Notification, ...)
PAYLOAD="$(cat)"                  # hook input arrives on stdin as JSON

# Try to extract a useful preview of the last assistant message.
# Falls back gracefully if fields are missing.
SUMMARY="$(
  echo "$PAYLOAD" | jq -r '
    .message
    // .transcript_path
    // empty
  '
)"

# If we got a transcript path, read the last assistant message from it.
if [[ -n "${SUMMARY:-}" && -f "$SUMMARY" ]]; then
  SUMMARY="$(
    tail -n 200 "$SUMMARY" \
      | jq -rs '
          [ .[]
            | select(.type == "assistant")
            | .message.content[]?
            | select(.type == "text")
            | .text
          ] | last // "(no text in last turn)"
        '
  )"
fi

# Truncate to Telegram's per-message ceiling (~4096 chars; leave headroom).
SUMMARY="${SUMMARY:0:3500}"

CWD="$(echo "$PAYLOAD" | jq -r '.cwd // empty')"
PROJECT="$(basename "${CWD:-unknown}")"

TEXT="[$EVENT_KIND] $PROJECT
${SUMMARY:-(no content)}"

curl -sS -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
  -d chat_id="${TELEGRAM_CHAT_ID}" \
  --data-urlencode "text=${TEXT}" \
  > /dev/null || true   # never fail the hook on network errors
```

Make it executable:

```bash
chmod +x ~/.claude/scripts/telegram-notify.sh
```

---

## Step 5 — Wire Up the Hooks

Open (or create) `~/.claude/settings.json` and add a `hooks` block. If you
already have other settings, merge the `hooks` key in — don't overwrite the file.

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/scripts/telegram-notify.sh Stop"
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/scripts/telegram-notify.sh Notification"
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/scripts/telegram-notify.sh SessionStart"
          }
        ]
      }
    ]
  }
}
```

### What each hook does

| Hook            | Fires when                                                              |
| --------------- | ----------------------------------------------------------------------- |
| `Stop`          | Claude finishes a turn (sends its final message of a response)          |
| `Notification`  | Claude is idle waiting for you, or asks for permission to run a tool    |
| `SessionStart`  | A new Claude Code session begins                                        |
| `SubagentStop`  | A sub-agent (Task tool) finishes — add if you want sub-agent pings too  |

If you find `Stop` too chatty, remove it and keep only `Notification` so you're
only pinged when Claude actually needs you.

---

## Step 6 — Test It End to End

1. Restart Claude Code (so it picks up the new `settings.json`).
2. Start a session: `claude` in any project directory.
3. Ask it something trivial: "echo hello".
4. When the turn ends, your phone should buzz with a Telegram message like:

   ```
   [Stop] my-project
   Done — echoed "hello".
   ```

If nothing arrives, see **Troubleshooting** below.

---

## Step 7 — Use It for Long-Running Tasks

Now you can leave Claude working unattended. A typical workflow:

```text
> Run the full test suite, fix any failures you can confidently fix,
  and commit each fix as a separate commit. Tell me when you're done
  or if you get stuck.
```

You'll get a Telegram ping:

- Every time Claude finishes a turn (intermediate progress)
- If Claude needs your permission for a tool call (`Notification`)
- If Claude finishes the whole task and waits for input (`Stop` + `Notification`)

---

## Troubleshooting

### No messages arrive at all

- Run the script manually with a fake payload:

  ```bash
  echo '{"message":"test from cli"}' | \
    ~/.claude/scripts/telegram-notify.sh Manual
  ```

  You should receive a Telegram message. If not, your token, chat ID, or
  network is the problem — not Claude.

- Check that `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are visible to
  Claude Code. Hooks inherit the environment Claude was launched from, so if
  you set the variables only in a new terminal, restart Claude there.

### Hooks aren't firing

- Run `claude --debug` and look for `hook` lines in the output.
- Confirm the JSON in `~/.claude/settings.json` is valid:
  `jq . ~/.claude/settings.json`.
- Make sure the script is executable: `ls -l ~/.claude/scripts/telegram-notify.sh`.

### Messages are truncated or empty

- Telegram caps message bodies at ~4096 characters. The script truncates at
  3500 to leave headroom for the header.
- Some turns end with tool-only output (no text). The script falls back to
  `(no text in last turn)` in that case — expected.

### I'm getting too many pings

- Drop the `Stop` hook from `settings.json`; keep only `Notification`. You'll
  only be pinged when Claude is genuinely idle / asking for input.

---

## Advanced: Periodic Progress Updates Mid-Task

Claude Code does **not** have a built-in timer hook ("ping me every 5
minutes"). If you want periodic updates *during* a long step, the simplest
options are:

1. **Tell Claude to ping you.** In your prompt:
   > After every file you change, run
   > `~/.claude/scripts/telegram-notify.sh Progress < /dev/null`
   > with a short status message.

2. **Wrap the work in a shell loop.** Have Claude write its progress to a
   file, then run a separate `tail -f` + curl loop that pushes updates to
   Telegram every N seconds.

3. **Use the `loop` skill.** From a Claude Code session you can run
   `/loop 5m /status` to have Claude re-run a status-check prompt every 5
   minutes and ping you via the same hook.

---

## Security & Hygiene

- **Don't commit your bot token.** Keep it in env vars or a file outside the
  repo (e.g. `~/.config/claude/telegram.env`).
- **Rotate the token** if it leaks: BotFather → `/revoke` → generate a new one.
- **Restrict the bot** to your own chat ID. The script above only sends to
  `TELEGRAM_CHAT_ID`, so even if someone messages the bot they won't receive
  anything from it.
- Hooks run with your full user permissions. Only put commands you trust into
  `~/.claude/settings.json`.

---

## Reference: File Layout After Setup

```
~/.claude/
├── settings.json                 # hooks configuration
└── scripts/
    └── telegram-notify.sh        # the notifier (executable)

~/.zshrc (or equivalent)          # exports TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID
```

That's the whole setup. Once it's in place, every Claude Code session on this
machine will report progress to your phone automatically.
