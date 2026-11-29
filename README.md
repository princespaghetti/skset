# skset - Manage Your Skill Sets

**skset** (short for "skill set") is a CLI tool for managing collections of LLM agent skills across multiple AI coding tools. Organize skills into reusable sets, maintain them in a central library, and distribute them to Claude Code, OpenCode, Codex, VS Code Copilot, Amp, Windsurf, Cursor, and Gemini CLI.

Follows the [Agent Skills open standard](https://agentskills.io/specification).

> [!IMPORTANT]
> **skset is no longer maintained, and this repository is archived.** Its functionality is now covered by the tools below. The existing release and Homebrew cask still work, but they will not get updates.

## Why skset existed, and where things are now

When agent skills first appeared, every coding tool read them from a different directory: `~/.claude/skills`, `~/.codex/skills`, `.github/skills`, `~/.cursor/skills`, and so on. Nothing installed a skill once and placed it where each tool expected it. If you used more than one agent, you copied folders around by hand and they drifted apart.

skset filled that gap. It gave you a single library at `~/.skset/library`, a list of where each tool looks, groups for pushing a set of skills together, validation against the spec, and `fetch` for pulling skills from GitHub.

That gap has since closed:

- **Agents converged on shared paths.** Many tools now read `.agents/skills` or each other's legacy directories, so there is less to fan out.
- **[`gh skill`](https://cli.github.com/manual/gh_skill)** (GitHub CLI v2.90.0+, in preview) installs skills from any GitHub repository into the right directory for a given agent. It supports version pinning, and it will be installed already for most people.
- **[`npx skills`](https://vercel.com/docs/agent-resources/skills)** (Vercel's `skills` CLI) installs from GitHub, other git hosts, or local paths into many agents at once. It supports project and global scope, and has `list`, `update`, and `remove`.
- **Plugins** now bundle a set of skills that installs, updates and uninstalls as one unit, which is most of what skset's groups did.

Both CLIs are actively maintained and now cover what skset was built to do, so this felt like the right time to wrap it up.

### Migrating

| skset | `gh skill` | `npx skills` |
| --- | --- | --- |
| `skset fetch gh:anthropics/skills/skills/pdf` | `gh skill install anthropics/skills pdf` | `npx skills add anthropics/skills --skill pdf` |
| `skset push my-skill --target claude-code` | `gh skill install <repo> my-skill --agent claude-code` | `npx skills add <repo> --skill my-skill -a claude-code` |
| `skset push --all` (global) | — | `npx skills add <repo> -g` |
| `skset inventory` | — | `npx skills list` |
| Groups (`skset push --group work`) | Package the group as a plugin, or keep it in a repository of your own and install from it | Same |

Skills you already pushed stay where they are, because skset only copied files. To stop using skset, run `brew uninstall skset` and optionally `rm -rf ~/.skset`. Before removing the library, move any skills there that exist nowhere else into a git repository.

The rest of this README documents skset as it was.

## Installation

```bash
brew tap princespaghetti/skset https://github.com/princespaghetti/skset
brew install skset
```

## Core Concepts

- **Skills**: Individual agent capabilities (e.g., "dependency-evaluator", "pdf-parser")
- **Library**: Your central collection of skills at `~/.skset/library/`
- **Groups**: Named skill sets for organizing related skills (e.g., "core", "work", "personal")
- **Targets**: AI coding tools where skills are deployed (Claude Code, OpenCode, etc.)
- **Sources**: Discoverable skill locations (e.g., marketplace plugins) - read-only

Groups let you manage skill sets as units: `skset push --group work` deploys your entire work skill set.

## Quick Start

```bash
# Initialize skset
skset init

# Fetch a skill from GitHub
skset fetch gh:anthropics/skills/skills/pdf --group core

# Or create a new skill
skset new my-skill

# Add it to a skill set (group)
skset add ./my-skill --group core

# View all your skills and groups
skset inventory

# Deploy your core skill set to all targets
skset push --group core
```

## Commands

### `skset init`

Initialize configuration and library.

```bash
skset init
```

### `skset new [skill]`

Create a new skill from template (interactive or with name).

```bash
skset new
skset new my-skill
```

### `skset add <path>`

Add an existing skill to the library.

```bash
skset add ./my-skill
skset add ./my-skill --group core
```

### `skset remove <skill>`

Remove a skill from the library.

```bash
skset remove my-skill
skset remove my-skill --force
skset remove my-skill --from-group work  # Remove from group only
```

### `skset validate [skill]`

Validate skills against the [Agent Skills specification](https://agentskills.io/specification).

```bash
skset validate my-skill
skset validate --all
```

### `skset inventory`

List all skills across library, targets, and sources.

```bash
skset inventory
skset inventory --library
skset inventory --target claude-code
skset inventory --group work  # Filter to show only skills in 'work' group
skset inventory --json
```

### `skset push [skill]`

Distribute skills from library to targets.

```bash
skset push my-skill
skset push --all
skset push --group work  # Push all skills in 'work' group
skset push my-skill --target claude-code
skset push my-skill --repo
skset push --all --dry-run
```

### `skset pull [skill]`

Import skills from targets into library.

```bash
skset pull my-skill
skset pull --all
skset pull --target claude-code
skset pull --all --from-repo
```

### `skset fetch <url>`

Fetch skills from remote GitHub repositories.

```bash
# Using GitHub shorthand
skset fetch gh:anthropics/skills/skills/pdf

# Using full GitHub URL
skset fetch https://github.com/anthropics/skills/tree/main/skills/pdf

# Add to a group and force overwrite
skset fetch gh:anthropics/skills/skills/pdf --group core --force
```

Supported URL formats:
- `gh:owner/repo/path/to/skill` - GitHub shorthand
- `github:owner/repo/path/to/skill` - Alternate shorthand
- `https://github.com/owner/repo` - Full URL (defaults to main branch)
- `https://github.com/owner/repo/tree/branch` - Full URL with branch
- `https://github.com/owner/repo/tree/branch/path` - Full URL with branch and path

### `skset groups`

Manage skill sets (groups). Groups let you organize skills into named collections and operate on them as units.

```bash
# List all groups
skset groups
skset groups list

# Create a new group
skset groups create work

# Add skills to a group
skset groups add work dependency-evaluator
skset groups add work security-scanner

# Remove a skill from a group
skset groups remove work dependency-evaluator

# Delete a group (skills remain in library)
skset groups delete work

# Use groups with other commands
skset push --group work           # Push all skills in 'work' group
skset inventory --group work      # Show only 'work' group skills
skset add ./my-skill --group work # Add skill and assign to group
```

## Configuration

Configuration is stored at `~/.skset/config.yaml` with support for 8 default targets:

- **claude-code**: `~/.claude/skills/` (global), `.claude/skills/` (repo)
- **opencode**: `~/.config/opencode/skills/` (global), `.opencode/skills/` (repo)
- **codex**: `~/.agents/skills/` (global), `.agents/skills/` (repo)
- **copilot**: `~/.copilot/skills/` (global), `.github/skills/` (repo)
- **amp**: `~/.config/agents/skills/` (global), `.agents/skills/` (repo)
- **windsurf**: `~/.codeium/windsurf/skills/` (global), `.windsurf/skills/` (repo)
- **cursor**: `~/.cursor/skills/` (global), `.cursor/skills/` (repo)
- **gemini**: `~/.gemini/skills/` (global), `.gemini/skills/` (repo)

`skset` also tracks documented compatibility paths as read-only sources and warns when multiple targets share the same directory.

## Skill Format

Skills follow the [Agent Skills specification](https://agentskills.io/specification) with a `SKILL.md` file containing YAML frontmatter and markdown instructions.

## Development

```bash
# Install dependencies
bun install

# Run CLI during development
bun run dev <command>

# Run tests
bun test

# Build standalone binary
bun run build
```
