# Project notes for agents

Deliberate decisions in this repo - do NOT silently revert them:

- This repo holds skills, agent instructions, and tool configs only. Personal memory about Ed is maintained separately and never belongs here; do not copy memory files into this repo.
- Repository changes follow the phased PR workflow in `agents/AGENTS.md`: present the plan first, then create the pull request automatically. Merging is always the owner's explicit manual step - never merge a pull request.
- `Ctrl+Space` is the leader/prefix key across WezTerm, tmux, and Herdr. Do not change it back to `ctrl+b`.
- The canonical global agent instructions live at `~/.config/AGENTS.md`; `agents/AGENTS.md` in this repo is its synced copy. Claude Code reads the canonical file through the import in `claude/CLAUDE.md` - do not duplicate the instructions into other files.
- The theme is Catppuccin Mocha across WezTerm and Neovim. Do not restyle one without the other.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
