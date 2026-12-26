# Skills

Agent skills I wrote for my own work. Each one is a folder with a `SKILL.md` that an AI coding agent loads when the task matches.

| Skill | What it does | Status |
|---|---|---|
| [think-tank](skills/think-tank/SKILL.md) | Tests a feature idea before anyone builds it. Breaks the idea into claims about the need, the benefit and the solution, gathers evidence, has separate reviewers try to refute each claim, and reports which claims held. | Used on real decisions |
| [prove-change](skills/prove-change/SKILL.md) | Makes an agent prove a code change. The agent writes the change as claims, attaches a check that can fail to each one, shows the check failing before and passing after, and reports what is proven, unproven and taken on faith. | Draft, not yet tried on a real change |
| [unslop-ui](skills/unslop-ui/SKILL.md) | Edits a screen down until it stops looking machine-made. Removes text and decoration that help nobody act, leaves one primary button per view, fixes rows, lists, tabs and hover states, and reports what was removed, changed and left alone. | Draft, not yet tried on a real screen |

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add onurkarali/skills
```

To install one skill:

```bash
npx skills add onurkarali/skills --skill think-tank
```

Or copy a folder from `skills/` into your agent's skills directory, for example `~/.claude/skills/`.

## Use

Ask for the skill by name ("run a think tank on this idea", "prove this change"), or let the agent pick it up from the description in each `SKILL.md`.

`think-tank` starts several subagents and reads widely, so it costs more than a normal answer. It is meant for decisions where being wrong is expensive.

## Licence

MIT. See [LICENSE](LICENSE).
