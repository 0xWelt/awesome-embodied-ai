# CRUSH.md - Codebase Reference for Agents

## Content boundary

This repository is awesome-embodied-ai (`https://github.com/0xWelt/awesome-embodied-ai`), one English list. The live site is `https://0xwelt.github.io/awesome-embodied-ai/`.

Company is one dimension of the list, not the only one. Keep `contents/companies/` with one file per company. Independently file every published robot body/product and every published embodied model as its own markdown file under `contents/robot-bodies/` and `contents/models/`. Key papers are added only after 0xWelt confirms them.

Out of scope:

- Papers that 0xWelt has not confirmed. Do not add a paper on your own.
- Hardware whose core selling point is AI but that is not a robot, such as AI phones, AI glasses, and AI wearables. Those belong in [awesome-ai-hardware](https://github.com/0xWelt/awesome-ai-hardware).
- Chips, NPUs, accelerators, dev boards, and edge-compute boxes.
- Models that drive agents but are not embodied or robot models. Those stay in [awesome-agent-ecosystem](https://github.com/0xWelt/awesome-agent-ecosystem) LLMs (`contents/llms/`).

Robot whole machines, including desktop companion robots, humanoids, and quadrupeds from embodied-robot companies, belong in this list, not in Awesome AI Hardware. Do not list the same company twice. Do not invent products or models that are not published on an official page.

## Taxonomy and placement

Three top-level sections under `contents/`:

- `contents/companies/` — embodied-intelligence and robot companies. One file per company. The description may keep a `Robot Bodies:` / `Models:` summary of what that company has published.
- `contents/robot-bodies/` — each published robot whole machine or platform is its own file. Type is a directory level under this section (yaal browse filter):
  - `humanoids/` — bipedal and humanoid whole machines
  - `quadrupeds/` — four-legged robot dogs and quadruped platforms
  - `wheeled-and-wheeled-legged/` — wheeled humanoids, wheeled dual-arm robots, and wheeled-legged platforms
  - `dual-arm-and-manipulation/` — dual-arm platforms, upper-body humanoids, and manipulation-focused bodies
  - `dexterous-hands/` — published dexterous hand products filed separately from whole machines
  Do not create a type folder with no entries. Do not split minor SKU/config variants; do split separately published named products. If a product could fit two types, pick the primary official type.
- `contents/models/` — each published embodied or robot foundation model (including VLA) is its own file. Keep this section flat unless model kinds become numerous enough to need type subfolders.

Company affiliation is a frontmatter `tags` value, not a folder. Use one stable slug per company that matches the company filename stem (for example `unitree`, `agibot`, `ai2-robotics`). Put that company tag on every product and model entry from that company. Because yaal treats multiple selected tags as OR, do not also encode product type as a tag when type is already a folder. Select a Robot Bodies type folder to see the same product class; select that section (or a type) and a company tag to narrow to one company. Tag filters appear only after a top-level category is selected, so a company tag cannot filter across Companies, Robot Bodies, and Models in one click; site search still matches the company tag across the site.

Papers are not a section yet. Add a `contents/papers/` folder only when 0xWelt has confirmed a key paper.

Every folder has `_meta.md` with YAML `title:` and a short English description in the body. yaal ignores a directory with no entries under it, so an empty section does not appear on the site until it has an entry.

## Entry format

Create one markdown file in the matching `contents/` folder:

```markdown
---
name: Product or Company Name
link: https://example.com
tags: [unitree]
---

Short English description with verified facts only.
```

Required frontmatter is `name` and `link`. Leave out a `command` field. Use the canonical official homepage for the company, product, or model, without UTM, referral, or affiliate parameters. Prefer the product or model homepage over a pricing page, docs subpage, or tracking redirect. A GitHub repository is acceptable only when the model has no separate homepage. The description is the markdown body. State only facts you can verify from official pages or from a dated official announcement you have actually read. The description is English. Name the company in product and model descriptions.

`tags` is required on Robot Bodies and Models entries: one company slug matching `contents/companies/<slug>.md`. Company entries do not need company tags.

`image` is optional. When present, it is an absolute `https` URL of an official widescreen product-interface or product preview, typically the official page's Open Graph image when that image is a product preview. Do not use a logo, wordmark, slogan card, promo card, pricing graphic, unofficial screenshot, or ad. Do not invent a URL, and do not commit image binaries. If no official product preview is available, omit `image`. Do not replace existing Booster and Noetix company images. The small card icon is derived from `link` and is not a frontmatter field.

Do not hand-bump the `yaal` submodule from a contents change. The pin moves only when this list deliberately adopts a newer yaal commit.

## Other lists

[yaal](https://github.com/0xWelt/yaal) is the index of these lists:

- [Awesome-Agent-Ecosystem](https://github.com/0xWelt/awesome-agent-ecosystem): Terminal products people open, the services agents call, the models that drive them, and the open standards they share. A tool that authors an image or video as code and then renders it belongs here, under Agent Services / Design.
- [Awesome-AI-Hardware](https://github.com/0xWelt/awesome-ai-hardware): Hardware products whose core selling point is AI or an AI agent.
- [Awesome-AIGC](https://github.com/0xWelt/awesome-aigc): Generative image and video models, and products whose core is model-generated images or video.
- [Awesome-Embodied-AI](https://github.com/0xWelt/awesome-embodied-ai): Published robot bodies and embodied models, plus key papers confirmed by the maintainer.
- [Awesome-LLM-RL](https://github.com/0xWelt/awesome-llm-rl): Open-source projects, tools, and learning resources for reinforcement learning with LLMs.

## Toolchain

This project consumes the [yaal](yaal/) submodule (Vite+ powered). Use
[Vite+](https://viteplus.dev) (`vp`) as the unified command entry point; ESLint,
Prettier, Husky, and lint-staged are no longer used.

## Build/Lint/Test Commands

**First run:** `cd yaal`

- `vp run build` - Build production bundle (auto-detects config and README)
- `vp run dev` - Development server (auto-detects config and README)
- `vp check` - Format, lint, and type-check in one pass (use `--fix` to auto-fix)
- `vp fmt` - Format only
- `vp lint` - Lint only
- `vp run parse-readme` - Parse README to generate tool data
- `vp install` - Install dependencies

## Code Style Guidelines

- **Imports**: TypeScript, no extensions, use `@/` alias for root
- **Formatting**: 2 spaces, single quotes, semicolons, trailing commas (Oxfmt)
- **Types**: Interfaces for props, strict TypeScript enabled
- **Naming**: PascalCase components, camelCase functions/variables
- **Error handling**: Try-catch with fallbacks, never throw in UI
- **Styling**: Tailwind CSS, custom classes in `globals.css`
- **Structure**: `/app` Next.js pages, `/components` React components
- **Config**: Use `lib/config.ts` for environment detection
- **Pre-commit**: `vp staged` runs automatically via `.vite-hooks/pre-commit`

## Single Test/Script Commands

- `cd yaal && vp node scripts/parse-readme.js` - Run single script
- `cd yaal && vp node scripts/generate-github-config.js` - Generate GitHub config
- Use `cd yaal && vp check` for quick quality validation
