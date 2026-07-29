# Creator Studio α

EC・SNS向けの画像編集、一括リサイズ、背景透明化、色変更、ロゴ合成、ZIP書き出しをブラウザ内で行うPWAです。
画像は端末内で処理され、通常の利用ではサーバーへアップロードされません。

## Cloudflare Pages

- Framework preset: None
- Build command: 空欄
- Build output directory: `/` または空欄
- Root directory: `/`

GitHubのリポジトリ直下に、このREADMEと同じ階層で `index.html` が来るようにアップロードしてください。

## 構成

- `index.html` — 画面構造
- `assets/css/app.css` — デザイン・レスポンシブ表示
- `assets/js/app.js` — 画像編集機能
- `assets/vendor/jszip.min.js` — ZIP生成ライブラリ
- `manifest.webmanifest` — PWA設定
- `sw.js` — オフラインキャッシュ
- `icons/` — アプリアイコン

## 更新時の注意

Service Workerを変更した場合は、`sw.js` の `CACHE_NAME` を変更すると最新版が反映されやすくなります。
