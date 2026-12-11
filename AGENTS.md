# Shared agent instructions — js-course-2024

The owner's fork of the "JavaScript" course repository (class work in `ClassWork/`, homework in `HomeWork/`, slides in `Presentations/`; the course README is in Ukrainian). The upstream repository is merged in from time to time.

## Working rules

- Learning material: explain, review and suggest; change files only when asked. Never rewrite the course's own files.
- Keep upstream merges clean: the owner's work goes in its own files, not into the course's.
- Uncommitted work belongs to the owner: never discard, stash or overwrite it.

## Agent files

This file is the instructions for every agent (Claude Code through `CLAUDE.md`, which imports it; Codex; Hermes Agent). The owner's conventions for agent files across all repositories: [TeamWork `.agents/README.md`](https://github.com/yustasstar/TeamWork/blob/main/.agents/README.md).
- Rules go here, complete on their own; `CLAUDE.md` only imports this file and adds Claude Code mechanics.
- A skill, when one is needed, goes in `.agents/skills/<name>/SKILL.md` (canonical); a subagent role in `.agents/agents/<name>.md`. The Claude Code and Codex copies are generated with `scripts/sync_agent_files.py` (copy it from the TeamWork repository with the first skill) and never edited by hand.

## Git

- Commits in the owner's name, `Iurii Sylaiev <104491859+yustasstar@users.noreply.github.com>`, English, focused.
- No trace of an agent in commits, branches or pull requests: no `Co-Authored-By` naming an AI, no "Generated with" line, no session links.
- Never commit secrets, tokens, cookies, browser state or machine-specific settings.
- Talk to the owner in Russian; everything written to the repository is English.
