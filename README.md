# モモタロウ・リブート

近未来×無双の桃太郎アクション（ブラウザゲーム）。three.js r128 の1ファイルHTML。

## 構成
- `public/index.html` … ゲーム本体（キャラ画像は埋め込み済み）
- `public/music/bgm1.mp3` … 1〜3章のBGM
- `public/music/bgm2.mp3` … 4章・終章のBGM
- `wrangler.jsonc` … Cloudflare Workers の設定（静的ファイルのみ、サーバー機能なし）

## 公開
`main` に push すると Cloudflare が自動で公開し直す。
セーブ（クリア状況・ベスト記録・設定）はブラウザの localStorage に保存される。

## 更新時の注意
曲や画像を差し替えるときはファイル名を変える（ブラウザのキャッシュ対策）。
