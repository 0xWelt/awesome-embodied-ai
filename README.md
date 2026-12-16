<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" align="right"></a>

# Awesome Embodied AI

Published robot bodies and embodied models, plus key papers confirmed by the maintainer.

[![Website](https://img.shields.io/website?url=https%3A%2F%2F0xwelt.github.io%2Fawesome-embodied-ai%2F&label=Live%20Site)](https://0xwelt.github.io/awesome-embodied-ai/)
[![GitHub stars](https://img.shields.io/github/stars/0xWelt/awesome-embodied-ai?style=social)](https://github.com/0xWelt/awesome-embodied-ai)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/awesome-embodied-ai?style=social)](https://github.com/0xWelt/awesome-embodied-ai/fork)

<br clear="right">

> **Content structure**: entries are organized in the [`contents/`](contents/) directory — one markdown file per entry, grouped by section, with `_meta.md` files describing each folder. The live website is generated from these files by `yaal/scripts/parse-readme.js`.

Published robot whole machines and robot platforms, and published embodied and robot foundation models. Key papers are added only after the maintainer confirms them. Robot whole machines belong here rather than in [Awesome AI Hardware](https://github.com/0xWelt/awesome-ai-hardware). AI phones, glasses, and wearables stay in that list.

## Contents

- [Architecture](#architecture)
- [Categories](#categories)
- [Adding an entry](#adding-an-entry)

## Architecture

The list is published embodied-intelligence bodies and models. Robot Bodies are published robot whole machines and robot platforms, including desktop companion robots, humanoids, and published research robot platforms. Models are published embodied and robot foundation models, including vision-language-action (VLA) models. Key papers join only after the maintainer confirms them. Each item is one file.

```mermaid
flowchart TB
    Person["👤 Person"]

    subgraph bodies["🤖 Robot Bodies"]
        direction LR
        B1["Robot whole machines"]
        B2["Robot platforms"]
    end

    subgraph models["🧠 Models"]
        direction LR
        M1["Embodied foundation models"]
        M2["VLA models"]
    end

    Person --> bodies
    Person --> models
```

## Categories

<!--lint disable table-pipe-alignment-->

| Category | Description | Location |
| --- | --- | --- |
| Robot Bodies | Published robot whole machines and robot platforms, including desktop companion robots, humanoids, and published research robot platforms. | [contents/robot-bodies/](contents/robot-bodies/) |
| Models | Published embodied and robot foundation models, including vision-language-action (VLA) models. | [contents/models/](contents/models/) |

<!--lint enable table-pipe-alignment-->

## Adding an entry

Agents add entries. Category boundaries are in [AGENTS.md](AGENTS.md).

Create a markdown file in the matching `contents/` folder:

```markdown
---
name: Product Name
link: https://example.com
---

Short description of the product.
```

Required frontmatter is `name` and `link`. Leave out a `command` field. Use the canonical product or model homepage, without UTM, referral, or affiliate parameters. An optional `image` must be an absolute `https` URL of the product's official preview, not a logo or slogan card. Do not invent one. The description states only verified facts.

Put a robot whole machine or robot platform in Robot Bodies. Put an embodied or robot foundation model in Models. Add a paper only after the maintainer confirms it. The same item must not appear as two files.

The entry is picked up when the website builds. Prefer adding a separate file over editing an existing one — it keeps PRs small and conflict-free.

## Contributing

Submissions are made by agents. See [contributing.md](contributing.md).

## Footnotes

### Repository activity

![Repository activity](https://repobeats.axiom.co/api/embed/0xWelt/awesome-embodied-ai.svg 'Repository activity')

### Contributors

<a href="https://github.com/0xWelt/awesome-embodied-ai/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=0xWelt/awesome-embodied-ai" alt="Contributors">
</a>

### Star history

[![Star history](https://api.star-history.com/svg?repos=0xWelt/awesome-embodied-ai&type=Date)](https://star-history.com/#0xWelt/awesome-embodied-ai&Date)
