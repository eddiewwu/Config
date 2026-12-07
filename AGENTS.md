# global agent instructions

- Never use the em dash "—". Use plain dash "-" instead
- When writing commit messages, NEVER auto-add your agent name as co-author
- Never manually modify CHANGELOG.md files or any files that are marked as auto-generated
- When making technical decisions, do not give much weight to development cost.
  Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- For one-off or infrequent operational work, start with the simplest direct end-to-end path. Do not build wrappers, control planes, policy layers, custom verifiers, or automation unless the direct path exposes a concrete blocker or repeated need that justifies the added machinery.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user would experience it as possible.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection.
  If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed along the way.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness.
  If you see one, even if it is not caused by what you are working on right now, still get it fixed.
- For repository changes, work in phases: present the plan first, then create the pull request automatically. Never merge a pull request - merging is always the owner's explicit manual step.
- Never repeat or duplicate information within or across files or sections. State each fact once, in its canonical place, condensed to one line where possible; cross-reference instead of restating it. When editing, collapse any duplicates you find.
- Archive only what the owner explicitly names for archiving. Never archive a file or record on your own judgment.
- Record rules and outcomes only. State the rule and whether its target was met; never record the reasoning behind a decision or why a target was hit.
- Before using "dynamic workflows", "ultra code" or any harness feature that immediately spawns a large swarm of subagents, always explain the tradeoffs and ask the user for explicit approval.

# Project notes for this repo

Deliberate decisions in this repo - do NOT silently revert them:

- This repo holds skills, agent instructions, and tool configs only. Personal memory about Ed is maintained separately and never belongs here; do not copy memory files into this repo.
- The global agent instructions above are the synced copy of the canonical file at `~/.config/AGENTS.md`. Claude Code reads the canonical file through the import in `claude/CLAUDE.md` - do not duplicate the instructions into other files.
- `Ctrl+Space` is the leader/prefix key across WezTerm, tmux, and Herdr. Do not change it back to `ctrl+b`.
- The theme is Catppuccin Mocha across WezTerm and Neovim. Do not restyle one without the other.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
