# 来々軒サイト（フルスクラッチCMS）

津田沼の中華料理店「来々軒」のサイト。管理画面からニュースと料理メニューを更新できるCMSをPHP + MySQLで構築する。

## 構成

- `public/` — ドキュメントルート。FTPデプロイではここだけをサーバーに転送する
- `public/admin/` — 管理画面（ニュース・料理メニューの更新）
- `src/` — アプリケーションロジック（Controllers / Models / config）。ドキュメントルート外に置き、直接アクセスされないようにする
- `database/migrations/` — テーブル定義（SQL）
- `.github/workflows/` — デプロイ用GitHub Actions

## デプロイ・ロールバック方針

`~/.claude/skills/site-deploy-rollback/SKILL.md` を参照。SSH非対応・FTPのみのレンタルサーバーを前提に、`main` push で自動デプロイ、ロールバックは過去コミット/タグを指定した再デプロイで行う。
