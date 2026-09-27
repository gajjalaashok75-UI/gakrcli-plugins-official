# XLSX Plugin

Comprehensive spreadsheet creation, editing, and analysis with support for formulas, formatting, data analysis, and visualization.

## Overview

This plugin packages the `xlsx` skill from the souls library as a first-class GAKRCLI marketplace plugin.

## Installation

```bash
/plugin install xlsx@gakrcli-plugins-official
```

## Usage

### Command

```text
/xlsx:use
```

### Agent

Ask GAKRCLI to launch `xlsx-agent` when you want focused help with this skill's workflow.

### Skill

The skill is available at:

```text
skills/xlsx/SKILL.md
```

## Plugin Structure

```text
xlsx/
|-- .gakrcli-plugin/plugin.json
|-- commands/use.md
|-- agents/xlsx-agent.md
|-- skills/xlsx/SKILL.md
|-- skills/xlsx/recalc.py
|-- skills/xlsx/LICENSE.txt
|-- README.md
`-- LICENSE
```

Some skills include additional references, scripts, assets, or nested skill files under `skills/xlsx/`.

## License

MIT License. See `LICENSE` for details. The bundled skill content retains its original licensing as described in `skills/xlsx/SKILL.md`.
