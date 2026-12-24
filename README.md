# Pack4Brand

Project repository for the Pack4Brand custom packaging business and website.

## Project workspace

This repository is the single source of truth for Pack4Brand's website code and project-specific context, including:

- Website pages, prototypes, assets and implementation notes
- Brand and design system
- Business positioning, service scope and factual-claim constraints
- SEO research briefs, keyword/SERP work and page mapping
- Marketing experiments, decisions, progress and operating notes
- Deployment, maintenance and technical documentation

## Current website status

HTML pages in this repository are design prototypes. Grok Bot recreated the site in WordPress using Elementor and Astra; a Local WP package was uploaded to the server via FTP, but the server setup is not fully working and the pages are incomplete. The long-term page-building/platform route remains undecided. Do not treat the HTML prototype or the separate public placeholder as the finished production site. See [`docs/PROJECT_STATUS.md`](docs/PROJECT_STATUS.md).

## Website continuation

- [Website Build Guide](docs/WEBSITE_BUILD_GUIDE.md) — durable handoff instructions for any AI/agent continuing WordPress work.
- [Design Context](docs/design-context.md) — approved visual system and page structure.
- [Asset Index](docs/ASSET_INDEX.md) — current WordPress media inventory.
- [Project Status](docs/PROJECT_STATUS.md) — current progress and open decisions.

## Structure

- `index.html` — HTML entry artifact for the prototype/placeholder; not the final production website
- `docs/` — project-specific briefs, design context, SEO and technical documentation
- `assets/` — project assets when added

## Working rule

Keep all Pack4Brand-specific materials in this repository. Do not place project-specific documents in the shared `personal-project-ai` repository. Notion is only the lightweight project dashboard for status, current phase, key progress, next step and this repository link.

Before changing the live site, inspect the current files and deployment configuration. Keep experimental changes on branches and verify the result before merging to the deployment branch.
