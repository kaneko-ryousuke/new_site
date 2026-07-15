# CLAUDE.md — 来々軒 ver2

## Goal
津田沼の町中華「来々軒」の公式サイトを、モバイルファースト・高速・保守しやすい構成で実装する。

## Stack
- PHP（フルスクラッチ、フレームワーク不使用）
- MySQL
- ドキュメントルートは `public/` のみ（FTPデプロイ対象）
- アプリケーションロジックは `src/`（Controllers / Models / config）に置き、ドキュメントルート外で直接アクセスされないようにする
- テーブル定義は `database/migrations/`

## Non-negotiable rules
- 店舗情報・価格・営業時間をビューへ直書きしない。DB（`database/migrations/` で定義するテーブル）を参照する。
- `verified`, `pending`, `draft` の情報状態をDBカラムとして保持する。公開画面は原則 `verified` のみ。
- 画像内に本文、価格、ボタン、ロゴを焼き込まない。
- 管理画面（`public/admin/`）からの入力は必ずバリデーション・エスケープする（XSS・SQLインジェクション対策、プリペアドステートメント必須）。
- すべての画像に適切なwidth/heightまたはaspect-ratioとaltを設定する。
- H1は各ページ1つ。
- SSH非対応・FTPのみのレンタルサーバーが前提。サーバー側の常駐プロセスやビルドステップに依存しない構成にする。

## Coding rules
- 1ファイル・1関数を肥大化させない。目安：1テンプレート（部分ファイル）200行以内、1関数50行以内。長くなる場合はセクション単位で `src/views/partials/` 等に分割する。
- DBアクセスは必ずプリペアドステートメント（PDO）を使う。文字列結合によるSQL組み立て禁止。
- 出力は必ずエスケープする（`htmlspecialchars($value, ENT_QUOTES, 'UTF-8')`）。ビュー側での生出力禁止。
- ビジネスロジック（価格計算、営業時間判定など）をビュー（テンプレート）に書かない。Controller/Model側に置く。
- 店舗情報・価格・営業時間・電話番号は複数箇所に直書きしない。必ず1つのデータソース（DBテーブル）から取得して表示する（本ファイル末尾の「Source of truth」参照）。
- 命名規則：PHPファイル・クラスはPSR-4準拠（クラス名はStudlyCase、ファイル名はクラス名と一致）。ビュー/部分ファイルはスネークケース（例：`menu-card.php`）。
- `.env` の値をコードへハードコードしない。DB接続情報は必ず `src/config/bootstrap.php` 経由で読み込む。
- 管理画面（`public/admin/`）は認証必須。セッション管理・CSRF対策を行う。
- 完了条件：構文エラーなし（`php -l`）、想定するCRUD操作を手動確認済み。

## HTML/CSS
- 見た目の調整のためだけに場当たり的なクラスを増やさない。スタイルは共通クラス・命名規則（例：BEM的な `block__element--modifier`）に沿って再利用可能な形で書く。
- HTMLは意味のあるタグ（`header`, `nav`, `main`, `article`, `section`, `footer` など）で組み立て、スタイル目的だけの無意味な `div` の入れ子（div soup）を避ける。
- インラインstyle属性の多用、`!important` の多用を避ける。CSSは独立したファイル（クラス経由）で管理する。

## SEO要件
- 全ページに固有の `<title>`、`<meta name="description">`、`<link rel="canonical">`、OG画像を設定する。
- トップページ・アクセスページには `LocalBusiness`（または `Restaurant`）のJSON-LD構造化データを出力する。住所・営業時間・電話番号はSource of truthのDBデータと必ず一致させる。
- FAQページは実際に画面上に表示している内容だけを `FAQPage` 構造化データに含める（非表示のQ&Aを含めない）。
- 料理詳細ページで `MenuItem`/`Product` 相当の構造化データを出す場合、価格が `verified` 状態のときのみ出力する。`pending`/`draft` の価格は構造化データに出さない。
- パンくずリストは画面表示と `BreadcrumbList` JSON-LDの内容を一致させる。
- 住所・営業時間・電話番号は全ページで同一データソースを参照し、表記揺れ（全角/半角、市外局番の書式など）をなくす。

## アクセシビリティ・パフォーマンス要件
- 色コントラストはWCAG AAを基準とする（本文は背景に対して4.5:1以上）。
- キーボードのみでアコーディオン・タブ・ナビゲーションを操作できること。
- すべての画像に意味のある `alt` を設定する（料理名・状況を簡潔に記述）。装飾目的の画像は `alt=""`。
- タップ領域は44×44px以上を確保する。
- H1は各ページ1つ、見出しの階層（h1→h2→h3）を飛ばさない。
- モバイル実測でLCP 2.5秒以内、CLS 0.1未満を目標とする。画像には必ずwidth/heightまたはaspect-ratioを指定し、レイアウトシフトを防ぐ。
- 初期表示に不要なJavaScriptを読み込まない。操作が必要な箇所のみ最小限のJSを使う。

## Design tokens
- primary: #8B0000
- primary-dark: #5F0A0A
- cream: #F7F1E7
- paper: #FFFDF8
- gold: #C7A25A
- ink: #2C2420
- muted: #6F6862
- success: #45624A

## Responsive
| 項目 | SP | Tablet | PC |
|---|---|---|---|
| ブレークポイント | 0-767px | 768-1023px | 1024px以上 |
| カラム数 | 4 | 8 | 12 |
| 左右余白 | 16px | 24px | 32-48px |
| 最大幅 | 100% | 100% | 1200px |
| カード列数 | 1列 | 2列 | 3列 |
| 本文幅 | 全幅 | 最大680px | 最大720px |
| セクション間隔 | 48-64px | 64-80px | 80-112px |

- カラムは見た目だけでなくDOM構造でも分ける。画像の上に固定座標で文字を重ねる実装は原則禁止。
- 最優先デバイスはスマートフォン。PC表示では情報量を増やすのではなく、余白と写真を拡張する。

## アセット命名・ディレクトリ規則
```
public/
├─ images/
│  ├─ hero/
│  ├─ menu/
│  ├─ story/
│  ├─ shop/
│  └─ og/
├─ illustrations/
│  ├─ people/
│  └─ decorations/
└─ icons/
source-assets/   ← 元画像の保管場所（Git管理外、公開しない）
```
- ファイル名は英小文字・数字・ハイフンのみ（例：`menu-chahan-01.webp`）。
- 元画像は `source-assets/` に保管し、公開用に最適化したものだけ `public/` 以下へ配置する。
- 同一画像でPC/SP別トリミングが必要な場合は `-desktop` / `-mobile` を付与する。
- 透過素材はPNGまたはSVG、写真はWebP/AVIF。JPEGのまま納品しない。
- 画像内に本文・価格・ボタン・ロゴ・地図を焼き込まない（前述の「Non-negotiable rules」参照）。

## Source of truth
- 店舗情報・営業時間: DB `business` テーブル
- メニュー: DB `menu` テーブル
- ニュース: DB `news` テーブル
- 読み物記事: DB `articles` テーブル
- 食べ方Tips: DB `tips` テーブル
