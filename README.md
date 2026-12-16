<div align="center">

<img src="docs/og.png" alt="PR Story: a Claude Code plugin that writes AI pull request descriptions explaining why the code changed" width="820">

# 📖 PR Story — AI Pull Request Descriptions for Claude Code

**Your AI agent wrote the code. PR Story tells reviewers _why_.**

A free, open-source [Claude Code](https://claude.com/claude-code) plugin that writes pull request descriptions explaining the reasoning behind AI-generated code: the goal, the decisions and rejected alternatives, the files touched, the commands and tests that actually ran, what was **not** verified, the risks, and where to start reviewing.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757)](https://docs.claude.com/en/docs/claude-code/plugins)
[![GitHub stars](https://img.shields.io/github/stars/aminulzisan/claude-code-pr-story?style=social)](https://github.com/aminulzisan/claude-code-pr-story/stargazers)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Install](#-install) · [Usage](#-usage) · [Example](#-example-output) · [FAQ](#-faq) · [Website](https://aminulzisan.github.io/claude-code-pr-story/)

</div>

---

## The problem

AI coding agents now open a large share of pull requests. The diff shows **what** changed, but reviewers are left guessing:

- Why did the agent do it this way?
- What did it try and throw away?
- Did the tests actually run, or does it just *say* they pass?
- What is risky, and where should I look first?

Most "AI PR description" tools only summarize the diff. That's the part the reviewer can already read.

## The fix

PR Story runs **inside the Claude Code session that wrote the code**, so it knows the things a diff can't show: the original goal, the alternatives considered, the commands that ran, and what was left unchecked. It turns that into a short, honest, review-ready PR description.

## ✨ Features

- 🧭 **Why, not just what.** Goal and reasoning come first.
- ⚖️ **Decision table.** Every real choice, with the alternative rejected and why.
- ✅ **Honest verification.** Only claims tests passed if they ran in the session. Anything unchecked is listed under **Not verified**.
- 🗺️ **Reviewer guide.** Tells reviewers which file to open first and why.
- 🧾 **Collapsible agent session log.** Context read, commands run, commits.
- 🔁 **Safe re-runs.** `--update` replaces only the PR Story block and keeps anything you wrote by hand.
- 🔒 **Privacy-aware.** Leaves out secrets, `.env` values, internal hostnames and absolute paths with usernames.
- 🪶 **Zero dependencies.** A single skill file. Uses `git` and the GitHub CLI (`gh`) you already have.

## 🚀 Install

In Claude Code, run:

```
/plugin marketplace add aminulzisan/claude-code-pr-story
```

```
/plugin install pr-story@pr-story
```

That's it. Requires [Claude Code](https://claude.com/claude-code). [GitHub CLI](https://cli.github.com/) (`gh`) is optional and needed only for `--create` / `--update`.

## 🛠 Usage

After Claude has made changes on a branch:

| Command | What it does |
|---|---|
| `/pr-story:story` | Writes the description and shows it. Asks before creating or updating a PR. |
| `/pr-story:story --create` | Opens a new pull request with the description. |
| `/pr-story:story --update` | Refreshes the PR Story section of the branch's open PR. |
| `/pr-story:story --base develop` | Compares against `develop` instead of the default branch. |
| `/pr-story:story --no-credit` | Leaves out the one-line footer credit. |

You can also just ask: *"open a PR for this"* or *"write the PR description"*. Claude picks up the skill automatically.

## 👀 Example output

<details open>
<summary><b>Add rate limiting to login endpoint</b> (rendered PR description)</summary>

> ### Why
> Login requests had no rate limit, so a single IP could try thousands of passwords a minute. This adds a per-IP and per-account limit to `/api/login` without slowing down normal users.
>
> ### Decisions
> | Decision | Alternative considered | Why this one |
> |---|---|---|
> | Sliding window in Redis | `express-rate-limit` in memory | The app runs on 3 instances; in-memory counts would be per instance. |
> | Limit per IP **and** per account | Per IP only | Per-IP alone misses attacks spread across many IPs. |
>
> ### Verification
> - [x] `npm test` — 148 passed, 0 failed (6 new tests)
> - [x] Manual: 6 rapid logins → 6th returned `429`
> - [ ] **Not verified:** behaviour when Redis is down
>
> ### Where to start reviewing
> 1. `src/middleware/rateLimit.ts` — window math and the fail-open path

</details>

Full example: [`examples/example-pr.md`](examples/example-pr.md)

## 🆚 How it compares

| | Diff-summary tools | **PR Story** |
|---|---|---|
| Explains what changed | ✅ | ✅ |
| Explains **why** and the alternatives rejected | ❌ | ✅ |
| Knows which tests actually ran | ❌ | ✅ |
| Flags what was **not** verified | ❌ | ✅ |
| Tells reviewers where to start | Sometimes | ✅ |
| Runs locally, no extra service or API key | Varies | ✅ |

## ❓ FAQ

**What is PR Story?**
A Claude Code plugin that generates pull request descriptions from your AI coding session: the reasoning, decisions, tests run and risks behind the code, not only a summary of the diff.

**Does it work with GitHub Copilot, Cursor or other agents?**
It's built for Claude Code. The output is plain GitHub Markdown, so anyone can read it. The template in [`skills/story/SKILL.md`](skills/story/SKILL.md) is easy to adapt to other agents.

**Does it need an API key or send my code anywhere?**
No. It runs inside your existing Claude Code session and uses your local `git` and `gh`. Nothing else is called.

**Can it describe commits made before the session?**
Yes. It reconstructs the story from the diff and commit messages, and says so, so reviewers know the reasoning is inferred.

**Will it overwrite what I wrote in the PR?**
No. `--update` replaces only the text between `<!-- pr-story:start -->` and `<!-- pr-story:end -->`.

**Does it work with GitLab or Bitbucket?**
`/pr-story:story` (print mode) works anywhere. Paste the output into your merge request. Direct create and update need GitHub CLI.

**Can I remove the footer credit?**
Yes, with `--no-credit`. Keeping it is a nice way to say thanks. ❤️

## 🗺 Roadmap

- [ ] Configurable template per repository (`.github/pr-story.md`)
- [ ] Auto-run after `gh pr create` via a hook
- [ ] Session timeline replay page
- [ ] GitLab `glab` support

Ideas welcome in [Issues](https://github.com/aminulzisan/claude-code-pr-story/issues).

## 🤝 Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). If PR Story saved you review time, a ⭐ helps others find it.

## 📄 License

[MIT](LICENSE) © aminulzisan

---

<sub>Keywords: Claude Code plugin, AI pull request description generator, PR description generator, AI code review, GitHub pull request template, AI agent transparency, Claude Code skills, explain AI-generated code.</sub>
