# オトマッチ（Otomatch）ランディングページ

関東（東京・神奈川・埼玉・千葉）のアマチュアオーケストラ・室内楽団と奏者をつなぐマッチングサービス「オトマッチ」の統合ランディングページです。

## 構成
- `index.html`: 単一ファイル完結の静的ランディングページ（Vercel 等でそのままホスティング可能）

## 公開前の設定手順
`index.html` 冒頭の `<script>` 内にある以下2つの定数を本番URLへ差し替えてください。
- `LINE_ADD_URL`: LINE公式アカウントの友だち追加URL
- `ORCHESTRA_PORTAL_URL`: Google Apps Script Webアプリの公開URL（`?mode=orchestra`）

## デプロイ先URL（メモ）
- Vercel: （デプロイ後に記入）
- GitHub: `https://github.com/yamasinn/otomatch-lp`
