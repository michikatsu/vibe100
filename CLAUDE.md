# バイブコーディング100日チャレンジ 共通ルール

毎日1つ、小さなWebアプリを作って公開する100日チャレンジ用リポジトリ。
全体計画と進捗の正本は `VIBE100_ROADMAP.md`（Day 1〜100のリストとステータス）。着手前に必ず確認し、完了時にステータスを更新する。
以下のルールをすべてのアプリ（Day 1〜100）に適用する。

## ディレクトリ構成

```
/
├── CLAUDE.md          # このファイル
├── index.html         # 一覧ポータル（Day 1〜100のカード一覧）
├── day001/index.html  # Day 1 のアプリ
├── day002/index.html
└── ...
```

- フォルダ名は `dayNNN`（3桁ゼロ埋め）。例: `day001`, `day042`, `day100`
- 各アプリは `dayNNN/index.html` の **1ファイル完結**（HTML / CSS / JS をすべて内包）
- 外部のCSS・JSファイル、ビルド工程、npm依存は使わない

## 必須要件

1. **レスポンシブ**: スマホ幅 **375px** で崩れず操作できること（`<meta name="viewport" content="width=device-width, initial-scale=1">`）。タップ対象は最低44px程度。PC幅でも中央寄せで見やすく。
2. **ログイン不要・外部APIキー不要**: 認証、サーバー、有料API、APIキーを必要としない。ブラウザだけで動くこと。
3. **データ保存は localStorage**: 永続化が必要なデータは `localStorage` に保存。キーは衝突回避のため `dayNNN:` プレフィックスを付ける（例: `day001:todos`）。
4. **Xシェアボタン**: 各アプリに設置。`https://twitter.com/intent/tweet?text=...&url=...` を使い、アプリ名と `#バイブコーディング100日チャレンジ` を含める。
5. **一覧への戻りリンク**: 各アプリの目立つ位置（ヘッダー等）に、ポータル `../index.html` へのリンクを置く。
6. **OGPタグ必須**: `<head>` に以下を含める。
   - `og:title` / `og:description` / `og:type`（website）/ `og:url` / `og:image`
   - `twitter:card`（summary_large_image もしくは summary）
   - `<title>` と `<meta name="description">`

## OGPテンプレート

```html
<title>Day 001｜アプリ名</title>
<meta name="description" content="一行説明">
<meta property="og:title" content="Day 001｜アプリ名">
<meta property="og:description" content="一行説明">
<meta property="og:type" content="website">
<meta property="og:url" content="https://michikatsu.github.io/vibe100/day001/">
<meta property="og:image" content="https://michikatsu.github.io/vibe100/day001/ogp.png">
<meta name="twitter:card" content="summary_large_image">
```

※ 公開URLは `https://michikatsu.github.io/vibe100/`（GitHub Pages）。`dayNNN` のURLは `https://michikatsu.github.io/vibe100/dayNNN/` とする。

## デザイン指針

- 清潔感のあるシンプルなUI（余白広め、角丸、淡い配色、システムフォント）
- 日本語UI。`lang="ja"`、`font-family` は日本語対応のシステムフォントスタック
- 色だけに頼らずコントラストを確保。`prefers-reduced-motion` を尊重

## コーディング規約

- 素のJavaScript（ES2015+）。フレームワーク・CDN読み込みは原則使わない
- `localStorage` の読み書きは `try/catch` で囲む（プライベートモード対策）
- ユーザー入力をHTMLに差し込む場合は `textContent` を使うかエスケープする
- 1ファイルは読みやすさ重視でコメントは要点のみ

## 新しい日のアプリを追加する手順

1. `dayNNN/index.html` を作成（上記必須要件をすべて満たす）
2. ルート `index.html` の `APPS` 配列に1件追加（`day`, `title`, `desc`, `tags`）
3. スマホ幅375pxで表示・操作を確認
