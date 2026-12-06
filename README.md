# bug-hunter-skill

An AI agent skill + prompt pair that turns a capable coding agent into a
disciplined open-source bug hunter:

**discover a promising repo → fork it → find a real bug → fix it with a
regression test → open a PR maintainers actually merge.**

## What's inside

| File | What it is |
| --- | --- |
| [SKILL.md](SKILL.md) | The full skill. Install it at `.claude/skills/oss-bug-hunter/SKILL.md` (or wherever your agent loads skills from). |
| [PROMPT.md](PROMPT.md) | A ready-to-paste prompt for autonomous one-shot runs: find → fork → fix → PR. |

## Quick start

1. Put `SKILL.md` where your agent loads skills from, or attach both files to
   the chat.
2. Export a narrowly scoped GitHub token:

   ```bash
   export GITHUB_TOKEN=ghp_your_token_here
   ```

   Fine-grained, limited to your forks, with `contents:write` and
   `pull_requests:write`.

3. Paste the prompt from PROMPT.md and run. One run lands one PR. Repeat.

## Philosophy

- One good merged PR beats ten ignored ones.
- No reproduction, no fix.
- No spam, no typo-farming, no unproven fixes — ever.

## راهنمای سریع (فارسی)

- `SKILL.md` کل مهارت است: پیدا کردن پروژه‌ی پتانسیل‌دار (مثل ریپوهای فعالِ کم‌ستاره در silentstars.dev)، فورک کردن، شکار باگ واقعی و ساختن PRای که مرج می‌شود.
- `PROMPT.md` یک پرامپت آماده است؛ آن را داخل ایجنتت پیست کن تا خودش پروژه پیدا کند، فورک کند، باگ بگیرد و PR بزند.
- توکن گیت‌هاب را فقط با دسترسی محدود (فقط فورک‌ها) بساز و هرگز داخل ریپو کامیتش نکن.
