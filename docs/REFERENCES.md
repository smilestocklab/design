# Design Reference Sources — 5 pairs / 10 upstream projects

Source: the five tool pairs shown in the user's reference screenshot, verified against their GitHub repositories on 2026-12-20. These are **links to upstream repositories**, not mirrored or bundled source code. Check the official README, current APIs, dependencies and licenses before installing, copying, or relying on any command.

## 1. Design extraction + theme tuning

**Extract Design MD**
- Main repo: https://github.com/google-labs-code/stitch-skills
- Specific skill: https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-design/skills/extract-design-md
- Role: derive structured design guidance from an existing frontend's visual features or source.
- Trigger: user provides a reference page/screenshot or asks to match an existing brand.
- Plain HTML: manually extract layout/typography/spacing/color into DESIGN.md when the skill is unavailable; do not claim extraction occurred without inspecting the reference.

**tweakcn**
- Repo: https://github.com/jnsahaj/tweakcn
- Role: visual shadcn/ui and Tailwind theme editor and inspiration for coherent token choices.
- Trigger: Tailwind/shadcn theming or design-token work.
- Plain HTML: translate selected theme values to CSS custom properties; don't introduce React/shadcn purely to use tweakcn.

## 2. Quality review + design specifications

**Impeccable**
- Repo: https://github.com/pbakaus/impeccable
- Role: agent-oriented design vocabulary, critique, audit and polish.
- Trigger: finishing or evaluating a completed UI, especially if it feels generic or visually inconsistent.
- Use: evaluate visual hierarchy, perceived quality, accessibility, spacing, responsive behavior, and unnecessary effects. Treat upstream's number of rules as version-dependent.

**awesome-design-md**
- Repo: https://github.com/VoltAgent/awesome-design-md
- Role: collection of design-system analyses and DESIGN.md examples to learn how to document decisions.
- Trigger: writing project-local DESIGN.md or comparing design principles.
- Use: learn structure and vocabulary, **not** copy a third-party brand's identity, text or graphics.

## 3. Functional components + measured motion

**shadcn/ui**
- Repo: https://github.com/shadcn-ui/ui
- Role: high-quality accessible component patterns for React-compatible stacks.
- Trigger: React-based admin dashboard, forms, menus, dialogs, tables.
- Plain HTML: implement semantic equivalents with native HTML/CSS/JS. Copying a React component directly into static HTML is not supported.

**Magic UI**
- Repo: https://github.com/magicuidesign/magicui
- Role: optional animated React components (e.g. subtle highlights, count-up, text entry effects).
- Trigger: a specific interaction benefits from animation.
- Plain HTML: recreate a focused effect using CSS keyframes or JS with `prefers-reduced-motion`. Avoid multiple competing effects or dependency-heavy imports.

## 4. Spacing scale + iconography

**Open Props**
- Repo: https://github.com/argyleink/open-props
- Role: CSS custom property vocabulary for spacing, sizing, typographic scales, radii, shadows, easing.
- Trigger: inconsistent gaps and sizing, a new CSS token layer, or responsive scales.
- Plain HTML: use a carefully chosen subset as variables or inspired values. Do not load entire libraries when a few tokens suffice.

**Lucide**
- Repo: https://github.com/lucide-icons/lucide
- Docs: https://lucide.dev
- Role: consistent line iconography.
- Trigger: UI buttons, controls, status indicators and navigation.
- Plain HTML: use available/pinned Lucide icons or licensed local SVG assets; never swap informative text for an unlabeled pictogram.

## 5. Controlled color + contrast

**Chroma.js**
- Repo: https://github.com/gka/chroma.js
- Role: color conversion, interpolation, scales and contrast-related calculations.
- Trigger: multiple color variants, palettes, states, dark/light themes.
- Plain HTML: compute tokens at design/build time; avoid runtime JS dependency if static CSS colors are enough.

**Leonardo**
- Repo: https://github.com/adobe/leonardo
- Role: generating palettes based on chosen contrast relationships.
- Trigger: accessible color scales and light/dark theme variants.
- Plain HTML: calculate a palette beforehand and place selected colors in CSS custom properties; always verify real text/background contrast.

## Choosing tools

- **Reference URL or screenshot provided?** Start with 1, then use 4 and 5 for tokens; finish with 2.
- **New dashboard?** Start with 2 and 4; use 3 only if the stack permits; verify usability before visual flourish.
- **Single static HTML requested?** Favor 4 and 5, apply 2 as an audit, recreate any 3 effects using CSS/vanilla JS.
- **Only a small fix?** Do not redesign the whole page. Use whichever reference directly addresses the problem.
- **Brand has established style?** Preserve it rather than imposing someone else's theme.

## Third-party safety and change management

- Upstream GitHub README is the current documentation source. APIs, package names, pricing, and availability can change.
- The 10 projects are *references*, not approvals to download arbitrary code or enable external network access.
- Check licenses and attribution when shipping copied implementation assets or packages. Don't copy brand marks or proprietary page designs without permission.
- Preserve users' existing functionality, accessibility, privacy protections, and deployment constraints.

Back to [README](../README.md).
