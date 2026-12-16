---
name: story
description: Write or update a pull request description that tells reviewers the story behind AI-written code — the goal, why each change was made, decisions and rejected alternatives, files touched, commands and tests actually run, what was NOT verified, risks, and where to start reviewing. Use when the user asks to open or create a PR, write, improve or update a PR description, summarize this session for reviewers, or runs /pr-story:story.
argument-hint: "[--print | --create | --update] [--base <branch>] [--no-credit]"
allowed-tools: Bash(git status:*), Bash(git branch:*), Bash(git log:*), Bash(git diff:*), Bash(git rev-parse:*), Bash(git symbolic-ref:*), Bash(gh repo view:*), Bash(gh pr view:*), Read, Grep, Glob
---

# PR Story

Turn this coding session into a pull request description a human reviewer can trust.
Reviewers can read the diff themselves. What they cannot see is **why** the agent did
what it did, what it tried and dropped, and what it never checked. That is the story.

Arguments: `$ARGUMENTS`

- `--print` (default when no PR exists and none was asked for): show the description, change nothing.
- `--create`: open a new PR with the description (`gh pr create`).
- `--update`: replace the PR Story section of the current branch's open PR (`gh pr edit`).
- `--base <branch>`: compare against this branch instead of the repository default.
- `--no-credit`: leave out the one-line footer credit.

## 1. Gather the facts from git

Run these (skip any that fail and say so; never invent output):

1. `git rev-parse --abbrev-ref HEAD` — current branch. If it is the default branch, stop and tell the user to branch first.
2. Base branch: `--base` if given, else `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`, else `git symbolic-ref --short refs/remotes/origin/HEAD` (strip the `origin/` prefix), else `main`.
3. `git log --oneline <base>..HEAD` — commits in this PR.
4. `git diff --stat <base>...HEAD` and, for files you need to understand, `git diff <base>...HEAD -- <file>`.
5. `git status --short` — if there are uncommitted changes, warn that they are not in the PR.
6. `gh pr view --json number,url,title,body` — whether a PR already exists for this branch.

## 2. Recall the session

From this conversation (not from guesses), collect:

- **Goal**: what the user wanted, paraphrased in one or two sentences.
- **Approach**: how the change solves it, and why this way.
- **Decisions**: each real choice, with the alternative that was rejected and why.
- **Context read**: key files or docs read to understand the problem.
- **Commands and tests**: what was actually run and the actual result (pass, fail, skipped).
- **Not verified**: anything not run, not tested, or tested only partly.
- **Follow-ups**: known gaps left for later.

If the commits were made outside this session, say the story is reconstructed from the diff and commit messages, and keep the "Decisions" section to what the evidence shows.

## 3. Write it

Use exactly this structure. Drop a section only if it would be empty. Keep it tight: a reviewer should get the point in 30 seconds and find detail in the collapsible log.

```markdown
<!-- pr-story:start -->
## Why

<1–3 sentences: the problem and the goal. No restating the diff.>

## What changed

- <change, in plain language> — `path/to/file`
- ...

## Decisions

| Decision | Alternative considered | Why this one |
|---|---|---|
| ... | ... | ... |

## Verification

- [x] <command or check that ran> — <result>
- [ ] Not verified: <what, and why>

## Risk and rollback

<What could break, who is affected, how to revert (usually: revert this PR).>

## Where to start reviewing

1. `path/to/most-important-file` — <why look here first>
2. ...

<details>
<summary>Agent session log</summary>

**Goal given to the agent:** <paraphrase>

**Context read:** `file`, `file`, ...

**Commands run:**
- `command` → <result>

**Commits:** <short list from git log>

</details>

<sub>📖 Story written with [PR Story](https://github.com/aminulzisan/claude-code-pr-story) for Claude Code</sub>
<!-- pr-story:end -->
```

With `--no-credit`, omit the `<sub>` line.

Title (only for `--create`): imperative, under 70 characters, e.g. `Add rate limiting to login endpoint`.

## 4. Rules

- **Honesty over polish.** Never write that tests pass unless you saw them pass in this session. If nothing was run, the Verification section says so plainly.
- **No secrets or private data.** Leave out tokens, keys, passwords, `.env` values, internal hostnames, absolute paths containing a username (use repo-relative paths), and anything the user marked private.
- **Repo-relative paths** in backticks, so GitHub renders them clearly.
- **Explain, don't restate.** "Rename `foo` to `bar`" is the diff. "Rename so it matches the API field, which removes the mapping layer" is the story.
- Match the language the user writes in.

## 5. Deliver

- `--print`, or no flag and no existing PR: show the description in a fenced markdown block, then ask whether to create the PR.
- No flag and a PR already exists: show it, then ask whether to update that PR.
- `--create`: write the body to a temp file, then `gh pr create --base <base> --title "<title>" --body-file <file>`. Report the PR URL.
- `--update`: fetch the current body with `gh pr view --json body -q .body`. If it contains `<!-- pr-story:start -->` … `<!-- pr-story:end -->`, replace only that block and keep everything else the author wrote. Otherwise append the block after a blank line. Write the result to a temp file and run `gh pr edit --body-file <file>`. Report the PR URL.
- If `gh` is not installed or not logged in, fall back to `--print` and tell the user to paste it.

Creating or editing a PR publishes text. Only do it when the user passed `--create` / `--update` or said yes to your question.
