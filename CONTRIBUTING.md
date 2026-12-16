# Contributing to PR Story

Thanks for helping! PR Story is a single Claude Code skill, so most changes are edits to
[`skills/story/SKILL.md`](skills/story/SKILL.md).

## Try your changes locally

```
claude --plugin-dir /path/to/claude-code-pr-story
```

Then make a change on a branch and run `/pr-story:story`.

## Guidelines

- Keep the output short and honest. Reviewers should get the point in 30 seconds.
- Never let the template encourage claiming tests passed when they did not run.
- Add or update [`examples/`](examples/) when the output format changes.
- Note user-facing changes in [`CHANGELOG.md`](CHANGELOG.md).

And yes: please open your PR with `/pr-story:story --create`. 🙂
