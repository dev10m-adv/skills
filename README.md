# Skills

Reusable skills for coding agents. This repository is the source of truth:
change a skill here first, then update the installed copies.

| Skill | What it does |
|---|---|
| [feature-audit](feature-audit/SKILL.md) | Audits one feature against Clean Architecture and separation of concerns. Reports only |

## Install or update

Copy the skill's folder into the skills folder of your agent. For Claude Code
that is `~/.claude/skills/`. Replace the whole folder, so no old files stay
behind.

## Rules for this repository

- It is public. No names, code, paths, findings or data from the projects
  where a skill was used.
- Only approved and validated changes are committed and pushed. Each skill
  describes its own process; for `feature-audit` see
  [maintenance/README.md](feature-audit/maintenance/README.md).
