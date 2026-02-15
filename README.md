# barcode_camera_demo

Vue + ZXing でカメラからバーコードを読み取る最小限のデモです。

getUserMedia の映像の向きが端末・ブラウザで異なる問題に対し、**0° と 90° の両方を試してデコードする**実装の参考用です。

## 技術スタック

- Vue 3 + Vite
- @zxing/library

## セットアップ・起動

```bash
pnpm install
pnpm dev
```

ブラウザで表示された URL を開き、「カメラを起動」でバーコードを映すと読み取った内容が表示されます。

## 注意

- カメラは **HTTPS または localhost** でのみ利用できます。
- スマホで HTTP のページではカメラは使えません。

## 関連記事

- [getUserMedia のカメラ映像の向きでハマった話（バーコード読み取り）](https://zenn.dev)（Zenn）

※ 記事公開後に URL を差し替えてください。
