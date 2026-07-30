# ProgettoGiano — progettogiano.it

Niche content portal for the keyword **"come fare un progetto di una casa gratis"** (Italian, geo: Italy). Hub-and-spoke architecture funneling conversions to https://progettare-casa.it/.

## File structure

```
progettogiano/
├── index.html                              Pillar guide (homepage) — the main keyword page
├── programmi-progettare-casa-gratis.html   Spoke 1: 7 free tools comparison + mobile tier
├── misure-checklist-progetto-casa.html     Spoke 2: measurement how-to + checklist (link magnet)
├── errori-progetto-casa.html               Spoke 3: 8 common mistakes
├── quando-serve-architetto-geometra.html   Spoke 4: legal boundary (CILA/SCIA/permesso)
├── disposizione-mobili-soggiorno-cucina.html  Spoke 5: furniture rules — living room & kitchen
├── disposizione-mobili-camera-da-letto.html   Spoke 6: furniture rules — bedroom, closet, home office
├── chi-siamo.html                          Trust: author page (E-E-A-T)
├── contatti.html                           Trust: contact (Bari address, form, map)
├── privacy.html                            Trust: GDPR privacy & cookie policy
├── assets/
│   └── checklist-progetto-casa.pdf         Downloadable checklist (Spoke 2 asset)
└── css/
    ├── global.css      Design tokens, reset, typography, header/footer, buttons,
    │                   cards, badges, tables, FAQ, icons, stripe band, forms
    ├── home.css        Pillar-specific (hero sunset band, steps, tool cards)
    ├── programmi.css   Spoke 1 (reviews, ratings, mobile grid)
    ├── misure.css      Spoke 2 (checklist groups, download panel)
    ├── errori.css      Spoke 3 (error blocks, fix callouts)
    ├── professionista.css  Spoke 4 (split columns, figure cards)
    ├── arredo.css      Shared by both furniture-placement pages (rule blocks)
    ├── contatti.css    Contact layout, map embed
    ├── chi-siamo.css   Author layout, stats strip
    └── privacy.css     Legal page styles
```

Flat `.html` files are used (not folder/index.html) per project navigation rule: all internal links point to files with the `.html` extension. All CSS lives in `/css/` — never in the root.

## Design system — "Sunset Editorial"

Derived from DESIGN-mistral.ai.md tokens: orange primary `#fa520f` (CTAs/links only), sunshine/cream palette, serif display (`--font-display`) + Inter stack (`--font-ui`), 8px buttons / 12px cards, no pill buttons. Signature elements on every page: hero/cream band, **sunset stripe band** above the footer, cream footer. All icons are inline SVG (24×24, 2px stroke, `currentColor`). No JavaScript, no external dependencies; mobile menu via CSS checkbox hack, FAQ via `<details>`.

## Link policy

- Pillar: exactly 3 dofollow links to `https://progettare-casa.it/` (one exact-match anchor `progettare-casa.it` in step 7 + 2 CTA banners).
- Each spoke: exactly 1 CTA banner to progettare-casa.it (contatti FAQ carries an additional contextual mention).
- Header menus: same-page `#anchors` only. Footer: links to all 8 pages.
- Outbound authority links (dofollow): official tool sites, CNAPPC (awn.it), Garante Privacy.

## How to add a page

1. Copy an existing spoke `.html`, update `<head>` (title ≤60 chars, description 150–160 chars, canonical, OG, JSON-LD).
2. Create `css/{slug}.css` if the page needs specific styles.
3. Header/footer markup is copied into each page — add the new page to the footer nav in **all** existing pages.
4. Link the new page contextually from the pillar's relevant section.

## Image placeholders

Every `figure.img-placeholder` contains an HTML comment with the generation prompt (warm sunset palette, ink-on-cream diagrams) and entity-bearing Italian alt text. Replace the `.img-frame` div with the generated `<img>` keeping the alt text.

## Publishing checklist

- Replace placeholder Maps embed if the address changes.
- Contact form is presentational (`action="#"`): wire a backend or form service before launch.
- Author identity (Marco Gianfrate) and contact details are editorially generated — confirm before go-live.
