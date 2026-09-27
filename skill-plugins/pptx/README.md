# PPTX Plugin

Presentation creation, editing, and analysis.

## Overview

This plugin packages the `pptx` skill from the souls library as a first-class GAKRCLI marketplace plugin.

## Installation

```bash
/plugin install pptx@gakrcli-plugins-official
```

## Usage

### Command

```text
/pptx:use
```

### Agent

Ask GAKRCLI to launch `pptx-agent` when you want focused help with this skill's workflow.

### Skill

The skill is available at:

```text
skills/pptx/SKILL.md
```

## Plugin Structure

```text
pptx/
|-- .gakrcli-plugin/plugin.json
|-- commands/use.md
|-- agents/pptx-agent.md
|-- skills/pptx/SKILL.md
|-- skills/pptx/html2pptx.md
|-- skills/pptx/ooxml.md
|-- skills/pptx/ooxml/
|-- skills/pptx/scripts/
|-- skills/pptx/LICENSE.txt
|-- README.md
`-- LICENSE
```

Some skills include additional references, scripts, assets, or nested skill files under `skills/pptx/`.

## License

MIT License. See `LICENSE` for details. The bundled skill content retains its original licensing as described in `skills/pptx/SKILL.md`.
