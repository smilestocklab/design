# DESIGN.md — SMILESTOCK Design System

> Version 1.0 / 2026-12-20. A flexible design decision framework, not a fixed theme. Any project-specific DESIGN.md takes precedence where it has grounded brand rules.

## Brand and direction

- Brand: **SMILESTOCK.LAB** (use the project's current official spelling and logo as coded).
- Concept: *Light up the World.*
- Sensibility: clean editorial typography, unmistakable hierarchy, accurate data, confident use of negative space, a restrained modern/industrial edge.
- Common brand choices: dark/black, deep ultramarine, vivid yellow, pale sky-blue. A gradient is acceptable when intentional and coherent with the brand; it is not the default solution.
- **Never assign a brand color purely because the tool output uses it.** Extract from an existing page or user reference first.

## A token-based system (suggested starting values, not immutable constants)

| Token | Light | Dark | Notes |
|---|---|---|---|
| `--bg` | `#F7F8FC` | `#11141C` | Page/background |
| `--surface` | `#FFFFFF` | `#1B202B` | Single level of elevation when necessary |
| `--text` | `#161923` | `#F3F6FC` | Primary text |
| `--muted` | `#596171` | `#B3BBCB` | Secondary text |
| `--border` | `#DADEEA` | `#394150` | Separation |
| `--primary` | `#2F40CE` | `#8794FF` | Action/accent; check actual contrast |
| `--highlight` | `#C6F025` | `#D5FC3A` | Reserved high-visibility accent |
| `--info` | `#137FB1` | `#64D8FA` | Information/supporting role |

Use the tokens as a *starting point* only when the project has no established palette; maintain existing site colors instead of changing them for aesthetics alone. Validate final WCAG contrast, including hover/disabled states; do not assume these pairs are compliant in every context.

## Visual hierarchy and composition

1. Identify **one primary action** per view. Navigation, current status, next step, and supporting details should be visually obvious.
2. Layout max-width typically 1120–1280px for dashboards; prose reads best at ~55–75 characters per line. Use contextual breakpoints rather than blindly copying screen-size presets.
3. Use an **8px rhythm** with 4px subdivisions. Spacing suggestions: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64px. Components should align to this scale except where typography requires optical correction.
4. Prefer 2–3 well-defined radius levels (e.g. 6px, 12px, 20px). Avoid random rounding differences.
5. Elevation: use borders/contrast/spacing before adding shadows. Avoid nesting many colored cards inside another colored card.
6. Type hierarchy: at least four meaningful roles—display/headline, section title, body, caption. For Japanese, use legible system sans or a correctly licensed typeface; avoid relying on a single large weight for all structure.
7. Minimum tap target roughly 44×44px when practical; visible focus state; no sole reliance on hover.

## Component behavior

- Design buttons as buttons; links as links. Every visible control must have a useful action and clear state.
- Show empty/loading/error/success states truthfully; never fabricate customer records, reviews, sales, ratings, or completed operations.
- For dense business dashboards, prioritize scanning, status grouping, filters and accessible tables over decorative graphics. Values and labels must remain selectable, readable, and copyable.
- Forms need explicit labels, validation, actionable error messaging and a logical keyboard order.
- Printable materials need deliberate print CSS and real-size verification—not just a screenshot representation.

## Animation, effects, and assets

- Use hover, focus and entry animation only if it clarifies interaction or hierarchy. Prefer 120–240ms for micro-interactions, 250–500ms for entrance; use `prefers-reduced-motion`.
- Avoid multiple simultaneous marquee/floating elements on crowded dashboards. User-facing operations must remain responsive even with animations disabled.
- Prefer recognizable **Lucide-style line icons**, consistent stroke width, and appropriately labeled buttons; emoji should not substitute for UI iconography.
- Optimize images; use meaningful imagery, not generic placeholder/watermarked stock.
- Don't use auto-playing audio; don't obscure data behind decorative motion.

## Tech-specific adaptation

**Self-contained HTML:** semantic HTML + componentized CSS custom properties + minimal vanilla JS. Recreate techniques inspired by shadcn/ui or Magic UI in this stack, without importing incompatible React components. Prefer pinned, reviewed dependencies; support offline/static rendering when requested.

**React/Tailwind:** shadcn/ui and Magic UI are appropriate *options* if compatible and already used or approved. Review package requirements and change scope first; avoid installing dozens of components for one section.

**Colors:** use Chroma.js and/or Leonardo to *calculate or verify* color scales when installed and appropriate. For simple HTML, documented precomputed CSS color values can be sufficient.

**Design extraction:** when a reference is supplied, derive a DESIGN.md from its hierarchy, typography, palette, spacing and interaction behavior. Never clone copyrighted text/logo/layout wholesale unless authorized.

## Practical acceptance checklist

- [ ] Existing project style and functionality preserved
- [ ] Single coherent hierarchy, no unexplained generic gradient
- [ ] Consistent spacing and icons, no card-within-card clutter
- [ ] Appropriate contrast and keyboard access
- [ ] Mobile (~320–375px), tablet and desktop verified
- [ ] Reduced motion implemented for moving UI
- [ ] All buttons, links, and forms function as labeled
- [ ] Error, empty, loading and success states verified
- [ ] No sensitive data embedded in public HTML or screenshots
- [ ] Notes clearly distinguish implemented vs tested vs unverified

Next: read [docs/REFERENCES.md](./docs/REFERENCES.md) and [docs/HTML_WORKFLOW.md](./docs/HTML_WORKFLOW.md).
