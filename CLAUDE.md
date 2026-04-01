# BCS Sapporo — AIエージェント運用ガイド

## リポジトリ概要

ボイラーセンターサービス（bcs-sapporo.com）の静的サイト。
Eleventy (11ty) v3 + Nunjucks テンプレートで構築。GitHub Pages でホスティング。

## 技術スタック

- **SSG:** Eleventy v3.x
- **テンプレート:** Nunjucks (.njk)
- **スタイル:** カスタム CSS（フレームワーク不使用）
- **デプロイ:** GitHub Actions → GitHub Pages
- **ドメイン:** bcs-sapporo.com（CNAME で設定）

## ディレクトリ構造

```
src/
├── _data/site.json     # サイト全体の設定データ
├── _includes/          # テンプレート
│   ├── base.njk        # ベースレイアウト（head, header, footer）
│   ├── page.njk        # 通常ページ用
│   └── service.njk     # サービス詳細ページ用
├── assets/
│   ├── css/style.css   # スタイルシート
│   └── images/         # 画像ファイル
├── service/            # サービスページ
├── index.njk           # トップページ
├── company.md          # 会社案内
├── faq.njk             # FAQ（アコーディオン）
├── contact.md          # お問い合わせ
└── privacy.md          # プライバシーポリシー
```

## ページの追加・編集

### 通常ページを追加
1. `src/` に `.md` ファイルを作成
2. frontmatter に `layout: page.njk`, `title`, `permalink` を設定
3. Markdown で本文を記述

### サービスページを追加
1. `src/service/` に `.md` ファイルを作成
2. `layout: service.njk` を使用（ページ末尾にCTAセクションが自動付与）
3. `site.json` の nav にリンクを追加

### 既存ページの編集
- 各 `.md` / `.njk` ファイルを直接編集
- テキスト内容は Markdown で記述

## site.json の変更

`src/_data/site.json` にサイト全体の設定を一元管理:
- `phone`: 電話番号（ヘッダー・フッター・CTAに反映）
- `hours` / `holidays`: 営業時間
- `address`: 住所
- `nav`: ナビゲーション構造
- `ga4`: Google Analytics 測定ID

## ビルド・プレビュー

```bash
# ローカルプレビュー（ホットリロード付き）
npm run dev

# ビルドのみ
npm run build
```

出力先: `_site/`

## デプロイフロー

1. `main` ブランチに push
2. GitHub Actions が自動でビルド・デプロイ
3. GitHub Pages で公開（bcs-sapporo.com）

手動デプロイは不要。コードを push するだけで反映される。
