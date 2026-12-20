# Design rules for AI coding agents

**Scope:** Any agent operating in this repository and any participating repo that links to this document. For requests to create, redesign, or output HTML/CSS/JS, landing pages, apps, dashboards, web views, or UI components, **read `DESIGN.md` and `docs/REFERENCES.md` before proposing implementation**. Apply `docs/HTML_WORKFLOW.md` during delivery.

## Required workflow

1. **Understand first:** inspect the current code, existing design tokens, UI states, breakpoints, and functional requirements. Never replace a working design wholesale without a specific request.
2. **Choose references deliberately:** pick 1–3 of the five tool pairs whose capabilities match the task. Consult their official documentation at the URLs in `docs/REFERENCES.md` when web access is available. If unavailable, follow the local summary and disclose that upstream could not be checked.
3. **Write/update DESIGN.md (project-local):** document type scale, color roles, contrast, spacing steps, radius, shadows, icons, animation principles, and responsive behavior before major UI changes. For very small edits, reuse the current project spec rather than generating unnecessary docs.
4. **Implement in the actual stack:** for a single self-contained HTML page, use HTML/CSS/vanilla JS and small compatible assets. Do not blindly import React-only shadcn/ui or Magic UI. In React projects, use compatible frameworks only when it provides a real benefit and the project permits dependencies.
5. **Avoid generic AI-template appearance:** no unexplained purple→blue gradients, repetitive cards-within-cards, decorative icons made of emoji, excessive glows, identical typography across all headings, or meaningless animation. Preserve deliberate brand use of those choices.
6. **Verify:** keyboard/tab access, readable contrast, 320–375px mobile, tablets, desktops, empty/loading/error states, reduced-motion support, interactive behavior, label/control pairing, and print layout where relevant.
7. **Protect current functionality and security:** do not break auth, API contracts, backend data, customer privacy, order statuses, payments, spreadsheet mappings, or deployments for a visual-only request.
8. **Respect licenses and provenance:** reference upstream techniques. Copy actual code, icon assets, or distinctive design elements only after checking applicable licensing and attribution; do not claim a third-party tool is installed if it has only been linked.
9. **Report what was done and tested**, separately identify anything still unverified (e.g. real-device UI or print testing).

## Rule when the user says "HTMLで", "HTML化", "サイトを作成", "LP", "画面をリバイズ", or similar

- Treat the user request as a trigger to consult the design library and existing project-specific DESIGN.md.
- Build **functional, runnable HTML** when asked for HTML: controls must work; no decorative dead buttons, fake data as real orders, or meaningless placeholder interactions.
- Let the user's stated style, project branding, and usability constraints override the example aesthetics. Do not turn the five pairs into a one-size-fits-all theme.
- **Do not browse solely to decorate**; visit upstream when it genuinely informs implementation, APIs, or licensing.

## Where this rule lives

Other repos should include an `AGENTS.md` pointer to:
https://github.com/smilestocklab/design

This file works for coding agents that read AGENTS.md. It does **not** by itself change the global system behavior of ChatGPT or other unrelated tools.
