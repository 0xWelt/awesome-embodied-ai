<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" align="right"></a>

# Awesome Embodied AI

Published robot bodies and embodied models, plus key papers confirmed by the maintainer.

[![Website](https://img.shields.io/website?url=https%3A%2F%2F0xwelt.github.io%2Fawesome-embodied-ai%2F&label=Live%20Site)](https://0xwelt.github.io/awesome-embodied-ai/)
[![GitHub stars](https://img.shields.io/github/stars/0xWelt/awesome-embodied-ai?style=social)](https://github.com/0xWelt/awesome-embodied-ai)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/awesome-embodied-ai?style=social)](https://github.com/0xWelt/awesome-embodied-ai/fork)

<br clear="right">

> **Content structure**: entries are organized in the [`contents/`](contents/) directory — one markdown file per entry, grouped by section, with `_meta.md` files describing each folder. The live website is generated from these files by `yaal/scripts/parse-readme.js`.

Company is one listing dimension. Each published robot body and each published embodied model is filed as its own entry. Key papers are added only after the maintainer confirms them. Robot whole machines belong here rather than in [Awesome AI Hardware](https://github.com/0xWelt/awesome-ai-hardware). AI phones, glasses, and wearables stay in that list.

## Contents

- [Architecture](#architecture)
- [Categories](#categories)
- [Adding an entry](#adding-an-entry)

## Architecture

Companies stay as one section. Robot Bodies and Models are separate sections with one file per published product or model. Robot Bodies use type subfolders so you can browse one product class. Every product and model carries a company `tags` slug matching `contents/companies/<slug>.md`, so after you open Robot Bodies or Models you can filter by company. Multiple tags are OR in yaal; type stays in the folder path, not as a second tag.

```mermaid
flowchart TB
    Person["👤 Person"]

    subgraph companies["🏢 Companies"]
        C1["One file per company"]
    end

    subgraph bodies["🤖 Robot Bodies"]
        direction LR
        H["Humanoids"]
        Q["Quadrupeds"]
        W["Wheeled / wheeled-legged"]
        D["Dual-arm / manipulation"]
        X["Dexterous hands"]
    end

    subgraph models["🧠 Models"]
        M1["Embodied foundation models"]
        M2["VLA and world-action models"]
    end

    Person --> companies
    Person --> bodies
    Person --> models
```

## Categories

<!--lint disable table-pipe-alignment-->

| Category | Description | Location |
| --- | --- | --- |
| Companies | Embodied-intelligence and robot companies. Each entry links to the official company homepage and may summarize published robot bodies and models. | [contents/companies/](contents/companies/) |
| Robot Bodies | Published robot whole machines and platforms, typed under humanoids, quadrupeds, wheeled and wheeled-legged, dual-arm and manipulation, and dexterous hands. | [contents/robot-bodies/](contents/robot-bodies/) |
| Models | Published embodied and robot foundation models, including vision-language-action (VLA) models. | [contents/models/](contents/models/) |

<!--lint enable table-pipe-alignment-->

## Adding an entry

Agents add entries. Category boundaries are in [AGENTS.md](AGENTS.md).

Create a markdown file in the matching `contents/` folder:

```markdown
---
name: Product Name
link: https://example.com
tags: [unitree]
---

Short description of the product. Name the company.
```

Required frontmatter is `name` and `link`. Leave out a `command` field. Use the canonical product, model, or company homepage, without UTM, referral, or affiliate parameters. Robot Bodies and Models entries must include a company `tags` slug that matches the company filename stem. An optional `image` must be an absolute `https` URL of the product's official preview, not a logo or slogan card. Do not invent one. The description states only verified facts.

Put a company in Companies. Put a robot whole machine or platform in the matching Robot Bodies type folder. Put an embodied or robot foundation model in Models. Add a paper only after the maintainer confirms it. The same item must not appear as two files.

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
