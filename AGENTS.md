# AGENTS.md

Project-specific instructions for AI agents working on the **GAKRCLI Plugins Official** repository.

## Project Overview

A curated directory of plugins for [GAKRCLI](https://github.com/gajjalaashok75-UI/GakrCLI), the terminal-first AI coding agent. Plugins extend GAKRCLI with skills, MCP servers, channel bridges, and external integrations.

**Requirements:** Node.js 20+, ripgrep in PATH.

## Repository Structure

```
gakrcli-plugins-official/
├── skill-plugins/        # Skill plugins (agents + slash commands)
├── external-plugins/     # External MCP integrations
├── channel-plugins/      # Messaging bridge plugins (Telegram, Discord, etc.)
├── mcp-plugins/          # MCP server plugins
├── schemas/              # JSON Schema for marketplace validation
├── .gakrcli-plugin/
│   └── marketplace.json  # Master plugin registry
├── souls/                # Source skill content (gitignored dev artifacts)
├── references/           # Reference material (gitignored)
├── CHANGELOG.md
├── README.md
└── LICENSE
```

## Git Conventions

- **Branch naming:** Use `feat/{plugin-name}`, `fix/{issue}`, `chore/{task}`
- **Commit messages:** Use the imperative mood. Reference plugin names explicitly.
- **Never commit** `souls/` or `references/` — these are gitignored local-only directories.
- When deleting external plugins and replacing them with skill plugins, update all three: `marketplace.json`, `README.md`, `CHANGELOG.md`.

## Plugin Layout

Each plugin follows this structure:

```text
plugin-name/
├── .gakrcli-plugin/
│   └── plugin.json      # Required manifest
├── commands/            # Slash command definitions
├── agents/              # Agent documentation
├── skills/              # Skill markdown files
├── hooks/               # Optional hooks (on-save, etc.)
├── .mcp.json            # Optional MCP configuration
├── LICENSE
└── README.md
```

**Required files:** `.gakrcli-plugin/plugin.json`, `README.md`, `LICENSE`.

## Marketplace Management

The `.gakrcli-plugin/marketplace.json` file is the single source of truth for all plugins. When adding or removing a plugin:

1. Update `marketplace.json` with the plugin's `name`, `description`, `version`, `author`, `category`, `source`, `homepage`, and `keywords`.
2. Add the plugin to the appropriate catalog section in `README.md` (Development, Documentation And Content, etc.).
3. Update marketplace stat counts in `README.md`.
4. Add an entry to `CHANGELOG.md` under `### Added` or `### Removed`.
5. Validate the JSON against `schemas/gakrcli-marketplace.schema.json`.

### Plugin Counts

- Total plugins: 81
- Skill plugins: 70
- MCP plugins: 5
- Channel plugins: 4
- External plugins: 2

### Categories

- `development` — Backend, frontend, DevOps, architecture
- `documentation` — Content creation, API docs, technical writing
- `design` — UI/UX, visualization, design systems
- `security` — Security analysis, ethical hacking, secure coding
- `database` — Database operations, migration, optimization
- `monitoring` — Logging, observability, analytics
- `productivity` — Business, legal, marketing, research
- `deployment` — CI/CD, cloud, infrastructure
- `channel` — Messaging bridges (Telegram, Discord, iMessage, etc.)

## Creating a New Skill Plugin

1. Create the directory under `skill-plugins/{name}/`.
2. Add `.gakrcli-plugin/plugin.json`:

```json
{
    "$schema": "../../schemas/gakrcli-marketplace.schema.json",
    "name": "{name}",
    "description": "Concise description of what this skill does.",
    "version": "1.0.0",
    "category": "{category}",
    "entry": "skills/{name}/SKILL.md",
    "agent": "agents/{name}-agent.md",
    "command": "commands/use.md"
}
```

3. Create `agents/{name}-agent.md` and `commands/use.md` (copy from `example-plugin`).
4. Copy skill content into `skills/{name}/`.
5. Add `README.md` and `LICENSE` (MIT for GAKRCLI-authored content; preserve original license for bundled skills).
6. Register in `marketplace.json`.
7. Update `README.md` catalog and counts.

## Creating a New Channel Plugin

1. Create `channel-plugins/{name}/` with `package.json`, `.mcp.json`, `plugin.json`.
2. Channel plugins require a local MCP server (Node.js) for routing messages.
3. Document the startup command in `README.md`:

```bash
gakrcli --channels plugin:{name}@gakrcli-plugins-official
```

4. Register in `marketplace.json` with `category: "channel"`.

## Creating a New MCP Plugin

1. Create `mcp-plugins/{name}/` with `.mcp.json` pointing to the MCP server.
2. The `.mcp.json` format:

```json
{
    "mcpServers": {
        "mcpServers": {
            "{name}": {
                "command": "uvx",
                "args": ["{server-package}"]
            }
        }
    }
}
```

3. Register in `marketplace.json` with `category: "development"` or the appropriate domain.

## Validation

Validate the marketplace JSON:

```bash
# Using Python with jsonschema
python -c "import json; json.load(open('.gakrcli-plugin/marketplace.json'))"
```

No formal CI/CD pipeline exists. All validation is done via the `schemas/gakrcli-marketplace.schema.json` file.

## File Encoding

This repository uses LF line endings. When files display CRLF warnings on Windows checkout, run:

```bash
git add --renormalize .
```

## Code Style

- Markdown files use ATX headings (`##`), not Setext.
- JSON files use 4-space indentation.
- Plugin names use kebab-case (e.g., `ai-engineer`, `cold-email`).
- Skill descriptions should match the phrasing used in `souls/` source material.

## Common Tasks

### Add a new plugin
1. Create the plugin directory and files.
2. Register in `marketplace.json`.
3. Update `README.md` catalog and stats.
4. Update `CHANGELOG.md`.
5. Commit with a descriptive message.

### Remove a plugin
1. Delete the plugin directory.
2. Remove the entry from `marketplace.json`.
3. Remove from `README.md` catalog and update stats.
4. Add entry to `CHANGELOG.md` under `### Removed`.
5. Commit with a descriptive message.

### Replace an external/MCP plugin with a skill plugin
1. Create the new skill plugin under `skill-plugins/`.
2. Delete the old external/MCP plugin directory.
3. Update `marketplace.json` (remove old, add new).
4. Update `README.md`.
5. Update `CHANGELOG.md` with both `### Removed` and `### Added` entries.
