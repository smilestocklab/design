# Standard HTML Design Workflow

Use this whenever a participating project asks for: **HTML出力／サイト制作／LP／管理画面／Webデザイン変更／既存ページの改善／React UI**.

## Before implementation

1. Read this project’s AGENTS.md, DESIGN.md (if available) and codebase. Then consult:
   - https://github.com/smilestocklab/design/blob/main/DESIGN.md
   - https://github.com/smilestocklab/design/blob/main/docs/REFERENCES.md
2. Identify the target format:
   - **single .html**: make self-contained HTML/CSS/JS or use explicit allowed assets.
   - **existing website**: preserve framework, routes, scripts, auth, styles, and APIs.
   - **React app**: consider compatible shadcn/ui and Magic UI, never assume they're preinstalled.
3. Extract actual intent: audience, primary CTA, mandatory fields, visual references, existing brand colors, desktop/mobile/print, accessibility.
4. Document or reuse a small set of design tokens and content hierarchy before implementation.
5. Choose at most the relevant source pairs; do not apply all 10 packages by default.

## Build and review

- Define hierarchy before decorative treatment; prioritize reading and action order.
- Establish color roles; check contrast, especially for small Japanese text.
- Set a consistent spacing scale, typographic roles, radius and icon stroke.
- Use natural micro-interactions for clear feedback, with reduced-motion support.
- Deliver functional controls with actual event handlers. Avoid mock success messages.
- Verify that filters work, forms validate, print buttons invoke a usable path, dialogs open/close, and empty/error states are clear.
- Audit mobile, tablet and desktop; avoid horizontal clipping and overlapping sticky UI.
- Preserve all business data, state management, secrets, invoices and external integrations unless the request explicitly authorizes changes.

## Deliverable report

Report succinctly:
- Which design sources were actually consulted, and what was borrowed conceptually.
- Files changed and the exact URL/branch/commit if published.
- Which behaviors were tested and what remains untested (real phone/printer, etc.).
- Any required user action (deployment, account connection, cache refresh).

## Copyable HTML request template

> `smilestocklab/design` の `AGENTS.md`・`DESIGN.md`・`docs/REFERENCES.md`・`docs/HTML_WORKFLOW.md` を参照してください。既存ブランドと機能を維持し、参考5組から必要なものだけ選んで、AIテンプレート感の少ないデザインを作成してください。画面の目的と主CTAを明確にし、読みやすい日本語、整った余白、統一アイコン、必要最小限の動き、モバイル対応、動作するボタンを重視してください。React専用部品は、単一HTMLならCSS/JavaScriptに置き換えてください。完了後に動作と表示を確認して報告してください。`

## Repository integration note

- Put a pointer to this policy in the **root `AGENTS.md`** for Codex-style coding agents.
- Put the same pointer in **root `CLAUDE.md`** for Claude Code and **`.github/copilot-instructions.md`** for Copilot when those tools are used.
- These files influence agents *that read the repository*; they are **not** a cross-product or cross-chat global memory setting in ChatGPT.

Back to [README](../README.md).
