# Website Build Guide — Pack4Brand

Last reviewed: 2026-12-25

## Read this first when continuing the website

This file is the handoff brief for any AI/agent continuing Pack4Brand website work outside the original chat.

Read in this order:
1. `AGENTS.md` — project rules and factual constraints.
2. `docs/design-context.md` — approved visual direction and page structure.
3. `index.html` — canonical HTML design prototype; use it as a visual/layout reference, not as production code.
4. `docs/PROJECT_STATUS.md` — current project state.
5. This file — current WordPress implementation map and next steps.
6. `docs/ASSET_INDEX.md` — WordPress media library inventory.

## Canonical design references

- **Approved visual baseline:** `docs/design-context.md`
- **Detailed page prototype:** repository-root `index.html`
- **Original editable design source:** Figma source was referenced in the design-context history, but its canonical file URL still needs verification. Do not invent or substitute a Figma link.
- **WordPress media:** use the media library of the connected Hostinger WordPress site; the asset inventory is in `docs/ASSET_INDEX.md`.

If a visual conflict exists, follow this priority:
1. User-confirmed prototype / reference screenshot.
2. `docs/design-context.md` for design tokens and behavior.
3. Existing WordPress implementation.
4. Agent-generated interpretation.

Do not simplify the design into generic rectangular cards. Preserve the editorial, asymmetrical composition, irregular pastel cut-paper shapes, playful hand-drawn details, large typography, layered images, varied image proportions and generous white space.

## Current connected WordPress workspace

- Site: https://icy-snow-caribou-84.hostingersite.com
- This is the connected WordPress workspace currently being edited through the WordPress connector.
- Do not assume it is the same deployment as the earlier Local WP + Elementor/Astra package. Keep these implementation states distinct until verified.
- Pages currently exist as drafts:
  - Home — ID 15, slug `home`
  - About — ID 16, slug `about`
  - Products — ID 17, slug `products`
  - Flexible Packaging — ID 18, slug `product-flexible-packaging`
  - Solutions — ID 19, slug `solutions`
  - Get a Quote — ID 20, slug `get-a-quote`
  - Contact — ID 21, slug `contact`
- The Home draft contains the 12-section structure from the approved design baseline, currently implemented in a custom HTML block with site-level CSS.
- Seven synced patterns were previously created: Hero, Benefits, Product Grid, Four-Step Process, Materials, FAQ, Quote CTA. Inspect before editing; do not recreate duplicates.
- The Home page is still Draft. Do not publish pages or change the front-page setting without an explicit launch instruction. The latest homepage QA pass temporarily published the page only to verify rendering, then restored it to Draft; it is not the public root homepage.
- The homepage enquiry form is currently a visual preview only and does not submit. Do not represent it as a working form.
- Existing homepage image repetition is a known placeholder issue: the same generated hero image is reused in several cards. The non-banner image slots now use distinct media-library images as temporary placeholders, per the user's instruction. They are placeholders, not final approved product/category assignments.
- The connected WordPress media library currently includes recent uploads from 2026-12-24. See the asset index. Image titles and alt text are mostly generic, so inspect the images before assigning roles or writing alt text.

## Implementation principles

### Page architecture
- Brand-front pages: Home, About, Contact — give these stronger visual composition and custom editorial layouts.
- Growth/content pages: Products, product detail, Solutions, educational articles — use 1–2 flexible page templates, with product-specific images and data.
- Reusable blocks: Hero, benefit strip, product grid, process steps, asymmetric image/text feature, material/finish cards, FAQ, CTA and enquiry form.
- Do not force every page into the same grid or repeat the same section sequence.

### Homepage
Use the 12 sections in `docs/design-context.md` as the required design checklist:
1. Header
2. Hero
3. Benefits
4. Product overview
5. How it works
6. Brand showcase
7. Materials & finishes
8. Use cases
9. Why Pack4Brand
10. FAQ
11. CTA + inquiry form
12. Footer

### Visual QA
Before considering a page complete, inspect desktop and mobile:
- Header/logo alignment and navigation.
- Headline scale and line breaks.
- Image quality, correct subject, crop and aspect ratio.
- Irregular shape contours and hand-drawn details.
- Alternating visual density and white space.
- Section rhythm; avoid repetitive card grids.
- CTA destinations and real form behavior.
- No overflow, clipping or unreadable text on mobile.

### Content accuracy
Follow the factual-claim constraints in `docs/design-context.md` and `AGENTS.md`. In particular, do not invent MOQ, price, lead time, certification, production capacity, supplier capabilities, customer cases or guarantees. Explain that sourcing and shipment are coordinated from China where relevant.

## Immediate next work

1. Review the Home draft visually in desktop and mobile previews; adjust proportions and typography against the prototype where needed.
2. Keep non-banner image slots as placeholders until final imagery is selected; update alt text when the actual subject is confirmed.
3. Finish About and Contact as brand-front pages; then apply flexible templates to Products, product detail and Solutions.
4. Connect a real enquiry form and email delivery before launch.
5. Keep all pages Draft until the user explicitly approves launch.

## Change logging

After each coherent implementation batch:
- Record pages/patterns/CSS changed and what remains incomplete in `docs/PROJECT_STATUS.md`.
- Update `docs/ASSET_INDEX.md` when assets are identified or added.
- Keep the prototype and design-context document intact unless the user approves a design change.
- Commit changes with a clear message. Do not claim a change is complete until the WordPress result has been checked.
