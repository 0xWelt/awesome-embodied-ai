<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" align="right"></a>

# Awesome Embodied AI

Published robot bodies and embodied models, plus key papers confirmed by the maintainer.

[![Website](https://img.shields.io/website?url=https%3A%2F%2F0xwelt.github.io%2Fawesome-embodied-ai%2F&label=Live%20Site)](https://0xwelt.github.io/awesome-embodied-ai/)
[![GitHub stars](https://img.shields.io/github/stars/0xWelt/awesome-embodied-ai?style=social)](https://github.com/0xWelt/awesome-embodied-ai)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/awesome-embodied-ai?style=social)](https://github.com/0xWelt/awesome-embodied-ai/fork)

<br clear="right">

> **Content structure**: entries are organized in the [`contents/`](contents/) directory — one markdown file per entry, grouped by section, with `_meta.md` files describing each folder. The live website is generated from these files by `yaal/scripts/parse-readme.js`.

Embodied-intelligence and robot companies, one file per company, each naming the company's published robot bodies and embodied models. Key papers are added only after the maintainer confirms them. Robot whole machines belong here rather than in [Awesome AI Hardware](https://github.com/0xWelt/awesome-ai-hardware). AI phones, glasses, and wearables stay in that list.

## Contents

- [Architecture](#architecture)
- [Categories](#categories)
- [Adding an entry](#adding-an-entry)

## Architecture

The list is organized by company: one company, one file. Each company entry names its published robot bodies — robot whole machines and robot platforms, including desktop companion robots, humanoids, and published research robot platforms — and its published embodied and robot foundation models, including vision-language-action (VLA) models. Key papers join only after the maintainer confirms them.

```mermaid
flowchart TB
    Person["👤 Person"]

    subgraph companies["🏢 Companies — one file per company"]
        direction LR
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
    end

    Person --> companies
```

## Categories

<!--lint disable table-pipe-alignment-->

| Category | Description | Location |
| --- | --- | --- |
| Companies | Embodied-intelligence and robot companies. Each entry links to the official company homepage and names the company's published robot bodies and embodied models. | [contents/companies/](contents/companies/) |

<!--lint enable table-pipe-alignment-->

## Adding an entry

Agents add entries. Category boundaries are in [AGENTS.md](AGENTS.md).

Create one markdown file per company in `contents/companies/`:

```markdown
---
name: Company Name
link: https://example.com
---

Company Name builds embodied robots. Robot Bodies: ... Models: ...
```

Required frontmatter is `name` and `link`. Leave out a `command` field. Use the canonical official company homepage, without UTM, referral, or affiliate parameters. An optional `image` must be an absolute `https` URL of an official widescreen preview of the company's robot product, not a logo or slogan card. Do not invent one. The description states only verified facts.

In the description, label the company's published robot bodies with `Robot Bodies:` and its published embodied models with `Models:`. Add a paper only after the maintainer confirms it. The same company must not appear as two files.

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
