# AGENTS.md

Adblock Plus filter list (`clickbait.txt`). Not executable code.

These rules apply to anyone — human or agent — changing the repository.

## Quick commands

Local validation (a smoke test only — see [Validator limitations](#validator-limitations)):

```bash
python3 scripts/validate_filters.py clickbait.txt
```

On Windows, use `python` instead of `python3`.

GitHub Actions runs the same validator on every PR. CI is the source of truth. There is no automated test suite beyond the validator; test rules against real pages when possible (manual).

## Before writing code

- **Don't reinvent the wheel.** Check other branches, old PRs and issues, and upstream projects first. If a working implementation exists, port it instead of writing a second, weaker one. Attribute borrowed code and check its license.
- **Read the documentation** for the APIs, formats, and tools you touch (Adblock Plus filter syntax, the validator script) before implementing.
- **Prefer an existing tool or library** over a custom implementation when it fits. **Ask first** before adding a dependency.

## Filter list rules

- Filter rules must stay valid ABP syntax.
- Keep `! Homepage` and license lines at top.
- Test rules against real pages when possible (manual).

## Code changes

- **Keep diffs minimal and readable.** Reviewers should see only the changes the task requires. Don't move, reorder, or reformat unrelated rules, comments, or documentation.
- **Don't delete, reword, or reformat comments that are still accurate.** Historical context that explains current behavior is worth keeping.
- **Verify behavior by running it**, not by reading the diff: run the validator, and test rules against real pages when possible. When a change is hard to test, say so and give a manual command or example.
- **Update all affected documentation** in the same change: README, code comments, and any guides the change affects. **Update this AGENTS.md** if the development guidelines change or there is something non-obvious that an agent needs to know in future jobs.
- **Don't hand-edit generated artifacts.**
- **Never commit credentials, secrets, or agent-generated scratch files** (summary notes, chat dumps, session logs).

## Validator limitations

`scripts/validate_filters.py` is a smoke test, not a filter parser:

- It recognizes only `[Adblock Plus x.y]` header blocks, and flags duplicates of them.
- It skips every line containing `##`, `#@`, `#?`, or `$`, so cosmetic rules and network options are not validated.
- It skips `@@` exception rules, `/regex/` rules, and lines starting with `#`.
- Network patterns get only a heuristic check: whitespace-free lines containing one of `| . * ^ /`.

## Commits

- Make every commit a **small, self-contained, working unit** that completes one coherent idea and nothing else. Its related documentation and configuration belong in the same commit.
- **Fold follow-up fixes into the commit that caused them** (`git rebase -i` with `fixup`) instead of stacking "fix" commits.
- **Write comprehensive messages.** Subject: a concise summary; body: the problem, the chosen approach, and trade-offs. Avoid meta-commentary about the commit process.
- **Use Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `perf:`, `build:`, `chore:`).
- Reference related issues (`Fixes #N`, `Partially addresses #N`).
- **Never commit agent-generated scratch files** (summary notes, chat dumps, session logs). If one is accidentally committed in an unmerged branch, remove it from history with `git rebase -i` rather than adding a "delete file" commit that leaves an add-then-delete pair.
- The human is the author; the agent is co-author (`Co-authored-by:` trailer).

## PRs and issues

- **Open a PR for every change; use a topic branch, not `master`.** Do not merge or close PRs or issues; leave that to the maintainer.
- **Rework an existing PR in place.** Back up the head branch before a force-push (`git push origin <head-branch>:backup/<head-branch>` and confirm the backup ref exists), then force-push with `--force-with-lease`. If anything goes wrong, restore from the backup.
- **Prefer small, reviewable PRs.** Each PR should have one scope; split unrelated fixes into separate PRs and cross-link related PRs and issues.
- **Don't expand a PR's scope** because a reviewer mentioned an out-of-scope issue; fix that separately and rebase on top.
- Address automated review comments (e.g. CodeRabbit) before flagging the PR for human review.
- PR description: **Background** (what should work), **Problem** (what is wrong), **Visible symptoms**, **What this changes** (scope and non-goals), **Tests**, **Related work** (when stacked PRs or merge order matter). It should stand alone for a reviewer who has not read the issue or agent chat.

## Done checklist

- [ ] Validator passes locally (`python3 scripts/validate_filters.py clickbait.txt`)
- [ ] Behavior verified: rules tested against real pages when possible, or a clear reason they can't be
- [ ] Affected docs updated (README, AGENTS.md)
- [ ] No credentials, secrets, or scratch files in the diff
- [ ] Commits are atomic and their messages explain why
- [ ] CI is green (monitor until it passes)
