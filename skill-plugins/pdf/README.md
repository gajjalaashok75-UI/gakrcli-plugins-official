# PDF Plugin

Comprehensive PDF manipulation toolkit for extracting text and tables, creating new PDFs, merging/splitting documents, and handling forms.

## Overview

This plugin packages the `pdf` skill from the souls library as a first-class GAKRCLI marketplace plugin.

## Installation

```bash
/plugin install pdf@gakrcli-plugins-official
```

## Usage

### Command

```text
/pdf:use
```

### Agent

Ask GAKRCLI to launch `pdf-agent` when you want focused help with this skill's workflow.

### Skill

The skill is available at:

```text
skills/pdf/SKILL.md
```

## Plugin Structure

```text
pdf/
|-- .gakrcli-plugin/plugin.json
|-- commands/use.md
|-- agents/pdf-agent.md
|-- skills/pdf/SKILL.md
|-- skills/pdf/forms.md
|-- skills/pdf/reference.md
|-- skills/pdf/scripts/
|-- skills/pdf/LICENSE.txt
|-- README.md
`-- LICENSE
```

Some skills include additional references, scripts, assets, or nested skill files under `skills/pdf/`.

## License

MIT License. See `LICENSE` for details. The bundled skill content retains its original licensing as described in `skills/pdf/SKILL.md`.
