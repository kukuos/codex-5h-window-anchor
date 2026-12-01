# Codex 5-Hour Quota Scheduled Refresh

Paste one prompt into Muse, and your Codex quota keeps refilling 3 minutes after it runs out — available whenever you want it, no watching the clock.

**English** | [简体中文](README.md)

## How to use

1. Open [PROMPT.en.md](PROMPT.en.md) and copy the full prompt.
2. If you like, tweak the three settings at the top: refresh interval, timezone, and whether to report every run.
3. Paste it into your Muse chat and hit enter. Muse does the rest: sign Codex in, verify the pipeline once, create the scheduled task, and tell you when it runs next.
4. Nothing to manage afterwards: silent on success, failures get reported.

## What it solves

Codex (ChatGPT subscription) quota works like a stopwatch: your first message starts a 5-hour countdown, and only when it runs out does your quota refill. It refills whenever you happened to start — often right in the middle of real work.

This setup has Muse speak a tiny message for you every 5 hours 3 minutes (just enough to get an "OK" back), so a new countdown starts 3 minutes after the previous round ends — your quota is always on a "refills as soon as it runs out" rhythm.

> Why 5 hours 3 minutes instead of exactly 5 hours? Scheduled tasks can fire a few minutes early; the extra 3 minutes is headroom so every run lands after the previous round has ended.

## FAQ

- **If it speaks while I'm working, will it mess things up?** No. If the countdown is still running, its message just counts inside the current round — it doesn't restart anything and doesn't interrupt you. When the round ends, the next automatic message starts the new one.
- **Does that message cost quota?** A tiny bit. It uses the lightest model and replies with a single OK, measured at about 1,941 tokens per run — negligible next to getting your quota back on time.

<details>
<summary>Technical details and pitfalls (optional)</summary>

The command each automatic message runs:

```bash
mkdir -p /tmp/codex-ping && cd /tmp/codex-ping && timeout 180 codex exec \
  --ephemeral --skip-git-repo-check -s read-only \
  -m gpt-6-luna -c model_reasoning_effort="low" \
  "Say OK only" < /dev/null
```

- `< /dev/null` is required — without it, `codex exec` waits for input and hangs.
- Don't pipe this command; a pipe masks its real success/failure.
- The model tier is what saves quota (lightest Luna + lowest reasoning effort), not a shorter prompt: the fixed overhead of one Codex request (system instructions, tool definitions, etc.) is the bulk.
- Only applies to Codex on a ChatGPT subscription; API-key pay-as-you-go billing has no 5-hour countdown.
- Run times drift 3 minutes later each round — inherent to a fixed interval, and it doesn't affect how it works.
- Don't switch to fixed daily clock times: in testing, scheduled tasks fired about 3–4 minutes early and could land inside a still-running round and be wasted.

</details>

## Requirements

- A machine with the Codex CLI installed, plus a Muse that can run scheduled tasks
- A ChatGPT subscription (Plus / Pro, or any plan whose quota refills in 5-hour rounds)

This has been running on a real account, at about 1,941 tokens per run; the automatic messages use the same account and quota as your own usage.

Chinese version: [README.md](README.md) · [PROMPT.md](PROMPT.md)

## License

MIT
