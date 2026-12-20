# SMILESTOCK Design Reference Library

**HTML / Webサイト / 管理画面 / LP を作るときの共通デザイン基準**。画像で共有された5組・合計10件の公開デザインプロジェクトを参照できるように整理したリポジトリです。

> このリポジトリは「設計の参照元と制作ルール」の保管場所です。各ツールを自動インストールしたり、第三者のデザイン・ソースコードを丸ごと複製したりするものではありません。

## 最初に読むファイル

1. **[AGENTS.md](./AGENTS.md)** — AIコーディングエージェント向けの必須作業手順。
2. **[DESIGN.md](./DESIGN.md)** — 色、文字、余白、動き、アクセシビリティ、モバイル対応の基準。
3. **[docs/REFERENCES.md](./docs/REFERENCES.md)** — 5組10ツールの公式GitHubリンク、適用判断、静的HTMLへの移植方針。
4. **[docs/HTML_WORKFLOW.md](./docs/HTML_WORKFLOW.md)** — HTML出力を頼まれた際の制作・レビュー手順と依頼文のテンプレート。

## 5組の参照先

| 段階 | リファレンス | 主な目的 |
|---|---|---|
| ① 参考から設計へ | [extract-design-md](https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-design/skills/extract-design-md) + [tweakcn](https://github.com/jnsahaj/tweakcn) | 参考デザインの構造を読み解き、色・文字・余白をテーマ化 |
| ② 仕上げの品質 | [Impeccable](https://github.com/pbakaus/impeccable) + [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 一貫性・階層・余白・アクセシビリティ・「AIテンプレ感」を監査 |
| ③ コンポーネントと動き | [shadcn/ui](https://github.com/shadcn-ui/ui) + [Magic UI](https://github.com/magicuidesign/magicui) | 機能的な部品、節度のあるインタラクション |
| ④ スケールとアイコン | [Open Props](https://github.com/argyleink/open-props) + [Lucide](https://github.com/lucide-icons/lucide) | 余白、サイズ、角丸、影、線アイコンを整える |
| ⑤ 色とコントラスト | [chroma.js](https://github.com/gka/chroma.js) + [Leonardo](https://github.com/adobe/leonardo) | ブランドカラーに沿った読みやすい配色を設計 |

## この仕組みが適用される範囲

- このリポジトリ内のデザイン制作作業：`AGENTS.md` が基準。
- 他のリポジトリ：ルートの `AGENTS.md` や `.github/copilot-instructions.md` に、このデザインライブラリを参照するルールを配置することで利用。
- ChatGPTの通常の会話：**GitHubへの保存だけで、すべての新規会話が自動的に読み込むわけではありません**。HTML制作の依頼時に `smilestocklab/design` を参照する旨を指定するか、プロジェクトのカスタム指示にリンクを追加してください。

## SMILESTOCK.LAB向けの運用

群青・水色・黒・ネオン色など、既存ブランドの資産は尊重します。**「紫×青のグラデーションを一律禁止」ではありません。** 理由なく毎回同じ見た目になること、カードの多重入れ子、絵文字による雑なUIアイコン化、過剰な発光演出を避けることが主旨です。

更新日：2026-12-20
