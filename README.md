# bug-hug-hunter-skill → moved to [jar-bug-hunter](https://github.com/Daronely/jar-bug-hunter)

> **This repository is superseded.** The skill, the prompt and the tooling now
> live in **[Daronely/jar-bug-hunter](https://github.com/Daronely/jar-bug-hunter)**,
> which is the maintained version.

The first version of this repo was a single skill file: find a promising repo,
fork it, fix one bug, open one PR. The new one keeps that discipline and adds
everything around it:

| What was added | Where |
| --- | --- |
| A full 8-phase loop (discover → rank → fork → hunt → fix → PR → inbox → honours) | [`SKILL.md`](https://github.com/Daronely/jar-bug-hunter/blob/main/SKILL.md) |
| A boot file any agent can start from | [`AGENTS.md`](https://github.com/Daronely/jar-bug-hunter/blob/main/AGENTS.md) |
| A zero-dependency CLI that mines Silent Stars, Good First Issue, Up For Grabs and GitHub search | [`jarhunt/`](https://github.com/Daronely/jar-bug-hunter/tree/main/jarhunt) |
| A merge-probability model with seven weighted signals | [`docs/SCORING.md`](https://github.com/Daronely/jar-bug-hunter/blob/main/docs/SCORING.md) |
| Inbox triage and reply etiquette | [`docs/INBOX.md`](https://github.com/Daronely/jar-bug-hunter/blob/main/docs/INBOX.md) |
| The merged-PR honours roll written into your profile README | [`docs/HONORS.md`](https://github.com/Daronely/jar-bug-hunter/blob/main/docs/HONORS.md) |

## Use the new one

```bash
git clone https://github.com/Daronely/jar-bug-hunter
cd jar-bug-hunter
export GITHUB_TOKEN=ghp_...          # contents:write + pull_requests:write
python3 -m jarhunt discover --langs python,typescript,go --out candidates.json
python3 -m jarhunt rank     --in candidates.json --top 5 --out shortlist.json
```

## راهنمای فارسی

این ریپو نسخه‌ی قدیمی است. نسخه‌ی کامل و به‌روز در
**[jar-bug-hunter](https://github.com/Daronely/jar-bug-hunter)** قرار دارد:
کشف ۱۰ پروژه‌ی پتانسیل‌دار، رتبه‌بندی بر اساس درصد احتمال مرج شدن، فورک،
شکار و فیکس باگ، پول‌ریکوست، جواب دادن به اینباکس، و نوشتن لیست PRهای
مرج‌شده در README پروفایل.
