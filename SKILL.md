---
name: oss-bug-hunter
description: >-
  Find promising open-source projects on GitHub and repo-discovery sites
  (silentstars.dev, goodfirstissue.dev, up-for-grabs.net, codetriage.com),
  fork them, hunt down a real bug, fix it with a regression test, and submit a
  small, well-written pull request that maintainers accept and merge. Use when
  the user wants to contribute to open source, land merged PRs, find
  "good first issue" opportunities, or run an autonomous bug-hunting run.
---

> **Superseded by [jar-bug-hunter](https://github.com/Daronely/jar-bug-hunter).** This file is kept for history only.

# OSS Bug Hunter

Turn the agent into a disciplined open-source contributor. The goal is never
"open a PR" — the goal is "get a PR **merged**". That standard drives every
decision below.

## What the agent needs

- A shell with `git`, and `curl` or a GitHub API client
- A GitHub token in the `GITHUB_TOKEN` env var, scoped as narrowly as possible:
  `contents:write` and `pull_requests:write` on your own forks
- A time budget: one run should complete in a single session

## Operating principles

1. **One run = one repo = one bug = one PR.** Merged PRs come from focus, not volume.
2. **Quality gate before activity.** If no candidate passes the filter in
   Step 1, stop and report. A forced PR is worse than no PR.
3. **Never spam.** No typo-farming, no whitespace-only PRs, no mass submissions,
   no "+1" comments on issues. Spam gets you blocked org-wide and poisons the
   well for every other contributor.
4. **Understand before fixing.** If you cannot explain the bug and prove it with
   a failing test, you are not ready to fix it.
5. **Respect maintainer time.** Small diffs, correct templates, green CI,
   patient follow-up.
6. **Follow house rules.** Read CONTRIBUTING.md, the PR template, the CLA/DCO
   policy, and the commit style of recently merged PRs — then imitate them
   exactly.

## Step 1 — Discover candidate projects

### Where to look

| Source | Address | Best for |
| --- | --- | --- |
| Silent Stars | https://silentstars.dev | actively maintained but underrated repos (high activity, low stars, low PR competition — ideal first targets) |
| Good First Issue | https://goodfirstissue.dev | issues curated for newcomers |
| Up For Grabs | https://up-for-grabs.net | projects explicitly asking for help |
| Code Triage | https://codetriage.com | daily digests of open issues |
| First Timers Only | https://firsttimersonly.com | the gentlest on-ramp |
| GitHub issue search | `label:bug state:open no:assignee "good first issue"` | direct issue mining |
| GitHub language search | `label:bug state:open language:python` (swap the language) | stack-specific bugs |
| GitHub API | `GET /search/repositories?q=topic:good-first-issue+pushed:>2026-11-01&sort=updated` | automation |

Why Silent Stars first: it ranks projects by an "undervalued score" (activity
divided by visibility). High activity with few stars means an enthusiastic
maintainer who almost certainly reads every PR — the highest merge-probability
target a hunter can pick.

### The potential filter — all boxes must be ticked

- [ ] Commits pushed within the last 30 days
- [ ] At least one PR from an **outside** contributor merged in the last 90 days
- [ ] Maintainers respond to new issues (check a handful; median under a week)
- [ ] CONTRIBUTING.md exists, or the PR process is written down somewhere
- [ ] A test suite exists and runs locally
- [ ] Open, unassigned issues labeled `bug` / `good first issue` / `help wanted`
- [ ] The bug you would fix lives in code you can fully build and test

### Hard skips

- Archived or read-only repositories
- No external PR merged in the last 6 months
- A CLA you cannot legitimately sign
- Mega-projects with formal processes (linux, kubernetes, chromium) — start smaller
- Trendy repos with 40+ open PRs and a months-long merge queue

## Step 2 — Pick the bug

Preference order:

1. A confirmed bug issue with reproduction steps, no assignee, no linked PR,
   opened 3–60 days ago (old enough to be real, fresh enough to be wanted)
2. A `good first issue` that a maintainer has confirmed in the comments
3. A bug you found yourself — valid only if you can prove it with a failing test

Good bug shapes — small diff, clear win:

- Edge cases: empty string, 0, negative numbers, unicode, very large input
- Off-by-one errors, swapped arguments, wrong comparison operator
- Missing error handling around I/O, network calls, or parsing
- Doc/code mismatch, wrong error message, misleading log line
- Platform-specific breakage with an identifiable cause
- Deprecated API usage that the project's own tooling flags

Skip:

- Feature requests disguised as bugs
- Design debates ("should we use X or Y")
- Security vulnerabilities — report privately via SECURITY.md instead of a
  public PR
- Anything that needs a refactor larger than ~200 lines

**Gate:** reproduce the bug locally, or write the failing test that proves it.
No reproduction, no fix.

## Step 3 — Fork and set up

Fork without the web UI:

```bash
curl -X POST -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/OWNER/REPO/forks
```

Then:

```bash
git clone https://github.com/YOUR_LOGIN/REPO.git
cd REPO
git remote add upstream https://github.com/OWNER/REPO.git
# install dependencies exactly the way CONTRIBUTING.md says
# run the FULL test suite before touching anything — the baseline must be green
```

If the baseline is already red for unrelated reasons, record it and mention it
in the PR later. Never "fix" failing tests you do not understand.

## Step 4 — Hunt (when no issue handed you the bug)

Work from the strongest signal to the weakest:

1. Run every static tool the repo offers: linter, type checker, `cargo clippy`,
   `go vet`, sanitizers.
2. Trace the exact error path the issue describes through the code.
3. Grep near the reported area for swallowed exceptions, bare `except:`,
   unchecked `unwrap()`, `!` non-null assertions, ignored return values.
4. Write the failing test first. If you cannot make it fail, you have not found
   the bug — go back to 1.

## Step 5 — Fix it properly

- Minimal diff, one logical change, no drive-by refactors or reformatting
- Add or extend a regression test that fails before the fix and passes after
- Run the whole relevant test suite, not just your own test
- Match the repo's code style, naming, imports, and commit-message format
- Update docs/changelog when the repo's convention requires it

Branch name: `fix/<issue-number>-<short-slug>`, e.g. `fix/214-empty-query-crash`.

## Step 6 — Submit a PR maintainers want to merge

Study the last 10 merged PRs and copy their conventions exactly.

Title: short, imperative, specific — `fix: crash on empty query string in search API`.

Description skeleton:

```markdown
## What
One-sentence summary of the bug.

## Why it happens
Root cause in code terms, with `file:line` references.

## The fix
What changed, and why this is the smallest correct change.

## How I tested
- New regression test `test_xyz` — fails on main, passes with this patch
- Full `make test` green locally

Fixes #<issue-number>
```

Before pressing the button, verify:

- [ ] CI green on the branch (if the repo has CI)
- [ ] The diff contains only intended files
- [ ] Issue referenced with `Fixes #N`
- [ ] CLA / DCO signed if required
- [ ] No secrets, tokens, or personal data anywhere in the diff

## Step 7 — After submission

- Answer review comments within 24–48 h; push fixes to the same branch; keep
  it short and technical.
- Rebase onto upstream `main` only when the repo asks for it.
- Never ping maintainers before ~14 days of silence, and only once after that.
- If the PR is rejected: thank them, close cleanly, log the reason, do not argue.
- One polite follow-up comment maximum after a month of silence.

## Red lines

- Never open a PR for a change you cannot explain line by line
- Never farm trivial PRs (typos, formatting, link bumps) to inflate numbers
- Never claim manual verification for a fix you only reasoned about
- Never add promotions, signatures, or "generated by" watermarks unless the
  repo explicitly allows it
- Never submit speculative fixes for unconfirmed issues
- Never touch dependencies you do not need to touch for the actual bug

## Quick API reference

| Action | Call |
| --- | --- |
| Search issues | `GET /search/issues?q=repo:OWNER/REPO+label:bug+state:open` |
| Search repos | `GET /search/repositories?q=language:python+pushed:>2026-11-01&sort=stars` |
| Fork | `POST /repos/{owner}/{repo}/forks` |
| Open PR | `POST /repos/{fork_owner}/{repo}/pulls` with `title`, `head`, `base` |
| Track PR | `GET /repos/{owner}/{repo}/pulls/{number}` — check the `merged` field |

## Definition of done

A run succeeds only when one of these is true:

1. A complete, green, well-described PR is open with a realistic chance of
   merging, **or**
2. The run stopped at a gate and produced a written report: what was searched,
   what was rejected, and why. Stopping cleanly is a valid, expected outcome.
