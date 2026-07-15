# 来々軒 ver2 仕様スターター

技術スタックは **PHP + MySQL**（フルスクラッチ、SSH非対応・FTPのみのレンタルサーバー前提）。

## 内容
- `design-concept-and-ai-implementation-spec.md`：**最新の正式仕様（技術スタック等はこちらが正）**
- `来々軒ver2_デザインコンセプト_AI実装仕様書.docx`：初期検討時の参考資料（旧版）。**技術スタック・データモデル・ディレクトリ構成の記述はNext.js/TypeScript前提のまま未修正。内容が `design-concept-and-ai-implementation-spec.md` と食い違う場合は必ずMarkdown版を優先すること**
- `../design/wireframes.html`：ユーザー提供ワイヤー
- `../design-assets/asset-manifest.md`：生成・撮影素材一覧

Claude Code / Codex用ルールはリポジトリルートの `CLAUDE.md` を参照（自動読み込みされるようここではなくルート直下に配置）。

## 推奨手順
1. 店舗情報とメニューを確認。
2. `verified/pending/draft` を整理（DBカラムとして管理）。
3. ワイヤーに沿ってデザイントークンと共通テンプレート（PHP部分ファイル）を実装。
4. 素材を用途別に生成・撮影。
5. Lighthouse、端末確認、店舗承認後に公開。
