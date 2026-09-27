# DOCX Plugin

Comprehensive document creation, editing, and analysis with support for tracked changes, comments, formatting preservation, and text extraction.

## Overview

This plugin packages the `docx` skill from the souls library as a first-class GAKRCLI marketplace plugin.

## Installation

```bash
/plugin install docx@gakrcli-plugins-official
```

## Usage

### Command

```text
/docx:use
```

### Agent

Ask GAKRCLI to launch `docx-agent` when you want focused help with this skill's workflow.

### Skill

The skill is available at:

```text
skills/docx/SKILL.md
```

## Plugin Structure

```text
docx/
|-- .gakrcli-plugin/plugin.json
|-- commands/use.md
|-- agents/docx-agent.md
|-- skills/docx/SKILL.md
|-- skills/docx/docx-js.md
|-- skills/docx/ooxml.md
|-- skills/docx/ooxml/
|-- skills/docx/scripts/
|-- skills/docx/LICENSE.txt
|-- README.md
`-- LICENSE
```

Some skills include additional references, scripts, assets, or nested skill files under `skills/docx/`.

## License

MIT License. See `LICENSE` for details. The bundled skill content retains its original licensing as described in `skills/docx/SKILL.md`.
