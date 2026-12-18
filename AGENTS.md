# AGENTS.md

Adblock Plus filter list (`clickbait.txt`). Not executable code.

These rules apply to anyone — human or agent — changing the code.

## Quick commands

Local validation (a smoke test only — see [Validator limitations](#validator-limitations)):

```bash
python3 scripts/validate_filters.py clickbait.txt
```

On Windows, use `python` instead of `python3`.

GitHub Actions runs the same validator on every PR. CI is the source of truth. There is no automated test suite beyond the validator; test rules against real pages when possible (manual).

## Before writing code

- **Don't reinvent the wheel.** Check other branches, old PRs and issues, upstream projects, and existing implementations on the web first. If a working implementation exists, port it instead of writing a second, weaker one. Always give attribution and links for anything borrowed, and verify license compatibility.
- **Read the documentation for the APIs, formats, and tools you touch** (or check `--help`/source when documentation is missing) before implementing; don't rely on memory for external contracts.

## Filter list rules

- Filter rules must stay valid ABP syntax.
- Keep `! Homepage` and license lines at top.
- Test rules against real pages when possible (manual).

## Code changes

- **Match existing conventions exactly.** When changing or adding code, follow the closest existing example as precisely as possible: copy wording, parameter descriptions, section structure, naming, and formatting from the nearest function of the same kind rather than paraphrasing or inventing new phrasing.
- **Keep diffs minimal and readable.** Reviewers should see only the changes the task requires. Don't move, rename, reorder, or reformat unrelated code, tests, comments, or documentation. If a move or rename is genuinely needed, do it in its own commit and explain why. Don't mix behavior changes with refactoring or renaming: combining them makes the diff unreadable.

## Testing and verification

- **Don't weaken tests or validation just to make a change pass.** If a test encodes behavior you are intentionally changing (e.g. a characterization test pinning a bug), update or remove it and explain why in the commit message. If it's unclear whether the old behavior is a bug or intended, ask first.
- **Verify changes by running them**, not by reasoning about the diff. Run the relevant test, validator, or command; if it can't be tested automatically, say so and give a manual command or example.

## Comments and documentation

- **Code comments explain *why*** — intent, edge cases, trade-offs — not *what*. If a comment only restates the code, make the code clearer instead. Don't delete, reword, or reformat comments, TODOs, or docs that are still accurate; keep the author's wording while it remains accurate, and avoid wording-only changes. Write comments for any future reader, not the current task: no meta-commentary about the development process (e.g. "fixing my commit according to instructions"), no comments that address the user's prompt, and no added comments on copied code that weren't there originally. Keep process discussions in chat, not in comments or commit messages.
- **Update all affected documentation** in the same change: README, code comments/docstrings, and any guides the change affects. If the project has translated READMEs, update them too when a change affects the English README.
- **Keep each fact in one home.** Put cross-cutting behavior in reference docs, repository process in contributor docs, and module-private contracts beside the code. Document current shipped behavior; put decision history and rejected alternatives in commit messages, PRs, or notes.
- **Keep docs free of process narration.** Remove reasoning transcripts, implementation narration, review history, and duplicated rationale; preserve behavior, failure modes, timing, ownership, exceptions, and consequences the reader needs.

## Hygiene and privacy

- **Don't hand-edit generated artifacts.** Edit the sources they are built from instead.
- **Never commit credentials, secrets, or scratch files** (summary notes, chat dumps, session logs). Credentials come from the environment; never write API keys or tokens into files that are committed, uploaded, or published.
- **Keep private names and personal details out of public artifacts.** Never name private downstream projects or codebases, real names, usernames, machine-specific paths, or internal document/case IDs in public code, tests, docs, commits, PRs, or issues. Describe the requirement generically and scrub private data before publishing. Public contributor identities, copyright/license notices, and attribution links for borrowed work are allowed; the restriction is on private or non-public details.

## Validator limitations

`scripts/validate_filters.py` is a smoke test, not a filter parser:

- It recognizes only `[Adblock Plus x.y]` header blocks, and flags duplicates of them.
- It skips every line containing `##`, `#@`, `#?`, or `$`, so cosmetic rules and network options are not validated.
- It skips `@@` exception rules, `/regex/` rules, and lines starting with `#`.
- Network patterns get only a heuristic check: whitespace-free lines containing one of `| . * ^ /`.

## Commits

- Make every commit a **small, self-contained, working unit** that completes one coherent idea and nothing else. Its tests, documentation, and related configuration belong in the same commit.
- **Fold follow-up fixes into the commit that caused them** (`git rebase -i` with `fixup`) instead of stacking "fix" commits. History should read as if each commit was correct the first time.
- **Use Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `perf:`, `build:`, `chore:`).
- Reference related issues in commits (`Fixes #N`, `Partially addresses #N`), and cross-link related PRs and issues with `#123` in both directions. When understanding a change, follow those links and treat the linked thread as one context.
- The human is the author; an AI agent helping is co-author (`Co-authored-by:` trailer).

## Writing commit messages and PR descriptions

Write for someone who has never opened the files, has no access to the conversation that produced the change, and will read this months later. The diff shows *what* changed; the message must supply the model of the system in which the change makes sense.

**Plain writing:** Write plainly and say things once. Use concrete subjects and verbs and short, direct sentences. Every sentence should add a new fact, reason, or instruction; cut filler, throat-clearing, and restatements of the same point. Avoid canned emphasis, rule-of-three lists, "not just X but Y" constructions, boilerplate summaries, unexplained jargon, and stale dates.

1. **Lead with the change.** One sentence: what changed and where. Then explain it properly.
2. **State the old behaviour as a spec.** What did the code assume, and what actually happens at runtime? Do not assume the reader can reconstruct it from function names or from the new code.
3. **Describe mechanisms, not verdicts.** Replace "flaky", "racy", "wrong" and "broken" with the sequence of events that produces the failure, quoting real input and output where possible. A label says something is bad; a mechanism says why.
4. **Explain how the old behaviour could look fine.** Where a false positive is possible, say what the passing case was actually measuring. That is usually the central insight, and it is the part a future reader cannot recover from the diff.
5. **Make the causal chain explicit and ordered.** Because A, B had no value; because B was absent, C could only guess. Use concrete nouns instead of "this" or "it" when the referent was a sentence or two back.
6. **Separate what changed from what deliberately did not.** Name the non-goal, and say where displaced responsibility or coverage now lives ("we no longer check X here; X is covered in Y"), so the next reader does not assume a gap.
7. **Keep it self-contained.** Describe the problem in words before citing issue or PR numbers, define terms on first use, and do not rely on the reader having followed the history. Links are supporting evidence, never the explanation: if understanding the change requires opening another issue or PR, the message is incomplete.
8. **Use prose for reasoning, bullets for parallel facts.** Complete sentences, one idea each. Length is not the constraint; clarity is. Chopping prose into Simple English does not make it clearer.

If you had to ask questions to understand your own change, those questions and their answers belong in the message.

Use these PR section headings: **Background** (what should work), **Problem** (what is wrong), **Visible symptoms**, **What this changes** (scope and non-goals), **Why you might not want to merge this**, **Tests**, **Related work** (when stacked PRs or merge order matter). The description should stand alone for a reviewer who has not read the issue or agent chat.

**Template:**

```
<one sentence: what changed, and where>
<background: how the thing behaves today, in terms a newcomer can follow>
<problem: the concrete failure, with real evidence, and why it could look fine>
<change: what now happens, what deliberately does not, and where that moved>
```

## PRs and issues

- **Update the PR description in the same push as the code.** Whenever an agent changes code in a pull request, it must update that PR's description in the same push. Any push that changes what the PR does updates the description, not only the first push; cover the summary, the what-changed list, the tests section, and any claim that there is no behavior change. If the scope of the change shrank during review, the description says what is actually in the diff now, and what was dropped. A PR description that contradicts the code is a bug, the same as a stale docstring or comment.

- **Call out new dependencies in the PR.** If a change adds, removes, or upgrades a dependency, say which one and why in the PR description.
- **Open a PR for every change; use a topic branch, not the default branch.** All changes must be submitted as PRs so they can be revised independently. If you are not the maintainer, do not merge or close PRs or issues, and do not delete branches that would close PRs; leave a comment with your recommended action and let the maintainer handle it. Maintainers may merge or close as appropriate.
- **Rework an existing PR in place.** Usually keep the existing PR and push updates to it rather than closing it and opening a new PR for the same idea — closing loses the review history and discussion. Replace the PR only when the approach is fundamentally different or the maintainer asks. Before force-pushing, fetch the current remote head and back up that verified SHA, not the rebased local branch (`git fetch origin <head-branch>`, `git push origin FETCH_HEAD:refs/heads/backup/<head-branch>`, and confirm the backup ref points to the same SHA), then force-push with `--force-with-lease=<head-branch>:<verified-sha>` (for example, save `remote_sha=$(git rev-parse FETCH_HEAD)` and pass `--force-with-lease=<head-branch>:$remote_sha`) so the push fails if the remote branch has moved since the backup; if anything goes wrong, restore from the backup. Exception: if the old head contains credentials, secrets, or committed scratch files, do not push that content to a remote backup — keep the backup locally, remove it from history, and rotate any exposed credential. Rebase standalone PRs on the default branch when updating an existing remote branch; rebase a stacked PR onto its updated parent branch instead.
- **Prefer small, reviewable PRs.** Split large efforts into stacked PRs with a clear merge order and list commits and what each one does in the description so reviewers can read commit-by-commit. Each PR should have one scope; split unrelated fixes into separate PRs and cross-link siblings. If a reviewer points out a problem outside this PR's scope, file it as a separate issue or PR and decline the suggestion for this PR rather than expanding scope.
- **Docstring wording and architecture changes are their own repo-wide PR.** Changing existing docstring text, docstring conventions, or the repository's structure/pipeline that is not required by the current behavior change is not a follow-up to tack onto an unrelated PR; open a separate PR that applies the change consistently across the whole repository, not just the files the current PR touches. Updates needed to keep docstrings and comments accurate for the behavior change in the current PR belong in that PR.
- **Say why the user might not want to merge it.** Every PR description must include a plain-English **Why you might not want to merge this** section, written for the person deciding whether to merge: state the tradeoffs, what it deliberately does not handle, and simpler alternatives considered. If there is genuinely no meaningful downside, say so in one line.
- **Address automated review comments (e.g. CodeRabbit) before flagging the PR for human review.** Verify each finding against the current code before acting; some comments are stale or out of scope. Reply with the reason when addressing a thread, and don't manually resolve threads your push already fixes — automated review re-runs on push and supersedes them. Manually resolve only stale, superseded, or out-of-scope threads, with an explanatory reply first.
- **Keep the PR a draft until CI passes**, then mark it ready for review; don't spend review attention (human or automated) on a red build.

## Maintaining this file

- **Update it with the code.** When architecture, entry points, commands, environment, or conventions change, update the relevant AGENTS.md in the same commit or PR. Keep any subsystem AGENTS.md files consistent with the root, and remove instructions that no longer match the code.
- **Treat contradictions as bugs.** If two rules conflict or a rule is outdated, stop and fix the contradiction first — or bring it up for a decision if fixing it is not yours to make — then follow whatever survives. Don't silently pick a rule or layer exceptions on top. If you can't follow a rule for a task, say so and what you did instead.
- **Keep this file concise and verified.** Check paths, commands, and architectural claims against the current checkout before adding them. Prefer repo-specific rules and link to other docs instead of duplicating them.
