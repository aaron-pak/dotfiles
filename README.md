# Dotfiles

Personal configuration maintained with an agent. Open this repository in Codex or Claude Code and ask for the change you want: “link my Ghostty config,” “install eli5 for Claude in this project,” or “set up this Mac.”

On a new Mac, install and sign into the intended harness, clone this repository to `~/projects/dotfiles`, open it as the working directory, and ask the agent to finish setup. [AGENTS.md](AGENTS.md) explains the ownership and workflow.

## Where things live

- `home/`: native application configs.
- `Brewfile`: portable Homebrew packages.

Personal skills and the global agent instructions live in [aaron-pak/agent-plugins](https://github.com/aaron-pak/agent-plugins), cloned to `~/projects/agent-plugins`. Claude Code and Codex install those skills as plugins from its marketplace, one plugin and one harness at a time. Its `instructions/AGENTS.md` and `instructions/CLAUDE.md` are linked by hand to `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md`.

Harness settings, plugin installations, and authentication stay local. There is no settings synchronization, installation registry, compiled CLI, or GNU Stow requirement.

## Linking and verification

The agent inspects existing files and chooses explicit sources and destinations, then creates each link with `ln -s` after checking that the destination is free. There are no runtime requirements beyond the shell.

Before committing, run:

```sh
git diff --check
```
