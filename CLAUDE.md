# LP制作プロジェクト

## Overview
ランディングページ（LP）の制作・改修プロジェクト。
HTML/CSS/JSによる静的サイト、またはVite+React構成で実装する。

## Stack
- HTML + CSS + Vanilla JS（シンプルなLP）
- または Vite + React + TypeScript（インタラクティブなLP）
- スタイリング: CSS Modules / Tailwind CSS
- アニメーション: CSS Transitions / GSAP（必要な場合）

## Structure
```
src/
  index.html        # エントリーポイント
  assets/
    images/         # 画像素材
    fonts/          # フォント
  css/
    style.css       # メインCSS
    variables.css   # CSS変数（色・フォント・余白）
  js/
    main.js         # メインJS
  components/       # 再利用パーツ（React使用時）
docs/
  design.md         # デザイン仕様 @docs/design.md
  copy.md           # コピー・テキスト原稿 @docs/copy.md
  tasks.md          # タスク管理 @docs/tasks.md
```

## Commands
```bash
# 開発サーバー起動
npm run dev        # Vite (port 5173)
# または
npx serve .        # 静的HTML

# ビルド
npm run build

# プレビュー
npm run preview
```

## Rules
- CSSは必ず `variables.css` のCSS変数を使うこと（直書き禁止）
- 画像は `assets/images/` に置き、必ずalt属性を入れること
- レスポンシブ対応必須：モバイルファースト（min-width）で書くこと
- コミット前に実機（スマホ幅375px・PC幅1280px）で表示確認すること

## Docs
詳細はタスクに応じて以下を参照：
- デザイン仕様 → @docs/design.md
- テキスト原稿 → @docs/copy.md
- 進行タスク   → @docs/tasks.md
