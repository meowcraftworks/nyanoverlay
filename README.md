# にゃんOverlay

いつでも脳裏にキャットあり — 背景写真に猫を二重露光風に合成できるWebアプリ。

**https://nyanoverlay.meowcraftworks.com**

## 特徴

- 画像処理はすべてブラウザ内で完結。**画像は外部に送信されない**
- AIによる背景切り抜き（U^2-Net / u2netp）も**端末内で推論**するため、APIも課金も発生しない
- オーバーレイは最大8枚。位置・拡大率・回転・不透明度・ブレンド・フェザーを個別に調整
- Canvas上でドラッグ移動、四隅ハンドル / ピンチ / ホイールで拡大縮小

## 構成

ビルド不要の静的サイト。`index.html` を開くだけで動く（AI機能のみサーバー経由が必要）。

```
index.html   UI
style.css    スタイル
script.js    合成ロジック・切り抜き・UI
_headers     Cloudflare Pages のキャッシュ設定
ai/          AI切り抜きの実行エンジンとモデル（ライセンスは ai/LICENSES.md）
```

## デプロイ

Cloudflare Pages（帯域無制限の無料枠）。このリポジトリの main への push で自動デプロイされる。
ビルドコマンドなし・出力ディレクトリはリポジトリ直下。

**なぜ GitHub Pages ではないか**: AIモデルの配布に1人あたり約7MBかかるため、
GitHub Pages の帯域目安（月100GB）だと約14,000人で上限に達する。Cloudflare Pages は帯域無制限。

## ライセンス

同梱している第三者ソフトウェア（u2netp: Apache-2.0 / ONNX Runtime Web: MIT。
いずれも商用利用可）については [ai/LICENSES.md](ai/LICENSES.md) を参照。

© 2026 meow.craft.works
