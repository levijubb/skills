# Skills

The agent skills I use day to day. Each one is a folder with a `SKILL.md` that works with Claude Code, Cursor, Codex or anything else that reads the [Agent Skills](https://agentskills.io/specification) format.

- **[code-review](./skills/code-review/SKILL.md)**: Read-only adversarial review for diffs, commits, branches, and PRs that checks for real bugs, silent failures, drift, and regressions without editing code.
- **[degrease](./skills/degrease/SKILL.md)**: Cleans up AI slop in a diff or branch—unnecessary comments, dead abstractions, style leaks, and low-signal tests—while keeping behavior and visual intent intact.
- **[ui-degreaser](./skills/ui-degreaser/SKILL.md)**: Strips the AI slop out of UI work, like eyebrow text, filler copy and generic layouts, plus code comments that add nothing.

## Install

```bash
npx skills add levijubb/skills
```

Or grab one skill for one agent:

```bash
npx skills add levijubb/skills --skill ui-degreaser -a claude-code
```

In Claude Code you can use the plugin marketplace instead:

```
/plugin marketplace add levijubb/skills
/plugin install ui-degreaser@levijubb-skills
```

If you want to add your own, start from [`template/`](./template/SKILL.md) and see [CONTRIBUTING.md](./CONTRIBUTING.md).

MIT licensed. See [LICENSE](./LICENSE).
