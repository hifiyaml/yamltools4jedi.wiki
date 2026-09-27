# yamltools4jedi Wiki

YAML tools for JEDI — easily read, edit, split, and reassemble large JEDI "super YAML" files while preserving exact formatting.

## Installation

```bash
pip install yamltools4jedi
```

## Pages

- [yamltools4jedi Guide](https://github.com/hifiyaml/yamltools4jedi/wiki/yamltools4jedi-guide) — Full usage guide with examples
- [Under the Hood](https://github.com/hifiyaml/yamltools4jedi/wiki/Under-the-hood) — Backend architecture
- [Command Line Tool: **yj**](https://github.com/hifiyaml/yamltools4jedi/wiki/yj) - Split, pack, compare super YAML files; dump, drop, modify any parts of a super YAML file.

## Overview

JEDI data assimilation configurations can span tens of thousands of lines with dozens of observers, each containing multiple filters. `yamltools4jedi` makes these manageable by letting you:

- **dump** — Extract and view a specific YAML block
- **drop** — Remove a block (e.g., drop an observer or a BEC component)
- **modify** — Replace a block with new content
- **split** — Split a super YAML or standalone observer YAML into observer/filter files
- **pack** — Pack split files into one JEDI-ready super YAML file
- **listfilter / removefilter / keepfilter** — Inspect or select filters by identifier (or category fallback)
- **sat_anchors** — Generate satellite and cloudy-radiance YAML anchors
- **JEDI query conversion** — Resolve full or short observer names and filter `identifier.name` to generic query paths

Extended operations (via `yjx`):
- Convert GETKF configs between observer/solver/post modes
- Filter observers using GSI `convinfo` and `satinfo` files
- Update satellite anchor blocks from satinfo

## Links

- [PyPI](https://pypi.org/project/yamltools4jedi/)
- [Source Code](https://github.com/hifiyaml/yamltools4jedi)
- [hifiyaml (underlying engine)](https://github.com/hifiyaml/hifiyaml/wiki)