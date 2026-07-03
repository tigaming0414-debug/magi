# MAGI SYSTEM — 三賢者合議 Webアプリ

Gemini APIに同じ議題を3つの人格(科学者/母/女)で問い、多数決で可決/否決を出すMAGIシステム風アプリ。

## フォルダ構成

| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体(1ファイル完結) |
| `manifest.webmanifest` | PWA設定(ホーム画面追加時の名前・アイコン) |
| `sw.js` | Service Worker(アプリ本体のオフラインキャッシュ) |
| `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` | アプリアイコン |

## 公開手順(GitHub Pages・無料)

1. [github.com](https://github.com) にログイン(アカウントがなければ Sign up)
2. 右上の「+」→ **New repository** → 名前を `magi` などにして **Public** で作成
3. リポジトリ画面の「uploading an existing file」リンクをクリック → この `magi-app` フォルダの中の**全ファイル**をドラッグ&ドロップ → **Commit changes**
4. リポジトリの **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** / **(root)** → **Save**
5. 1〜2分待つと `https://ユーザー名.github.io/magi/` で公開される

## スマホでアプリとして使う

- **Android (Chrome)**: URLを開く → メニュー(⋮)→「アプリをインストール」
- **iPhone (Safari)**: URLを開く → 共有ボタン →「ホーム画面に追加」

以降はホーム画面のMAGIアイコンから全画面アプリとして起動します。

## セキュリティについて

- **APIキーはコードに含まれません**。リポジトリをPublicにしても安全です
- キーは「この端末にキーを保存」にチェックした場合のみ、**その端末のブラウザ内(localStorage)** に保存されます。サーバーには送信されません(Google APIへの認証を除く)
- 共有端末では「保存キーを削除」を押してから閉じてください

## モデルと無料枠

無料枠はモデルごとに別枠(分あたり/日あたり上限)。429エラーが続く場合は画面のMODELセレクタで別モデルに切り替えてください。日あたり上限のリセットは太平洋時間0時(日本時間16時頃)。

## ローカルでも動く

`index.html` をダブルクリックすればそのままブラウザで動作します(PWA機能はhttps配信時のみ有効)。
