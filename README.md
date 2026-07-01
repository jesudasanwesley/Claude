# Bounteous Brand Design System

Generated from the **Base BNTS** design system by mapping `2026_Bounteous_BrandGuide_V3.pdf`
onto the base parameters (Step 10). The base system was **not modified** — this is a
separate output that supplies only Bounteous's mapped values against the base structure.

## Token tiers (W3C DTCG)
- `tokens/core/` — raw brand primitives: the four tonal ramps (Indigo, Purple Rain, Deep
  Violet, Electric Blue), the Midnight neutral ramp, radii, and Nunito Sans type.
- `tokens/semantic/` — intent roles aliasing core (brand.primary, brand.interactive,
  gradient.cta, background/surface/text/border per theme, link, accent, feedback).
- `tokens/base/` — component roles consuming semantic (action.primary/secondary/ghost/
  destructive, surface.card incl. glass, form.field).

## Build output
- `build/css/core.css`, `semantic.css` — custom properties (`--ds-*` prefix), with a
  `[data-theme="dark"]` block that flips the Midnight base and Purple Rain accent.

## Component
- `components/button.html` — headless button styled **only** from `--ds-*` variables
  (no hardcoded brand values). `preview.html` is the same, self-contained for viewing.

## Brand rules encoded
- Identity = **Indigo `#33139F`**; interactive (links, bullets, rules) = **Purple Rain `#853EFF`**.
- CTA = **Electric Blue → Purple Rain** gradient, **pill** shape; solid Purple Rain fallback.
- Radii restricted to **24px** (interactive) and **4px** (static) only; CTA = pill.
- Typeface **Nunito Sans**; weights ExtraLight/Light/Regular/Semibold/Bold (no Extrabold/Black).
- **Glass Effect** cards on dark backgrounds only, 24px radius.

## Open decisions (system defaults applied — confirm or replace)
1. **Status colors** (success/warning/error/info) — brand defines none; values in
   `semantic.json` under `feedback` are **system defaults**, not brand-derived.
2. **Type scale** — `fontSize.*` are base defaults; the guide gives no px sizes.
3. **Spacing, grid, breakpoints, motion, border styles** — left at base.
