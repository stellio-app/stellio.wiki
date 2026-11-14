> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · **リモート／モバイルアクセス** · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# リモート／モバイルアクセス

## スマートフォンとタブレット
- ライブラリへのモバイルアクセス用 **QR コード**（**インストール可能な PWA**）。
- **Android コンパニオンアプリ**：専用 QR コード（設定 → モバイルアクセス）で APK をダウンロードできます。内部／外部アドレスの自動切り替え、QR によるペアリング、印刷から直接の写真撮影、OpenPrintTag NFC タグの読み書きに対応します。
- **Android アプリの更新**：起動時に GitHub で公開された新バージョンをダイアログでお知らせし、ワンタップでダウンロードとインストールができます（チェックサム検証済み）。
- タブレット／スマートフォン向けの全画面**ワークショップモード**。

[![Android アプリの更新](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/android-update.png)

## リモートアクセス
- **Cloudflare Tunnel**（無料、ランダムまたは固定アドレス）、または Cloudflare を避けるための**カスタムアドレス**（ドメイン名、DynDNS、VPN、Tailscale など）。ワンクリックで Cloudflare に戻せます。
- 一時的な**共有リンク**（24 時間、1 回限り）。

## アカウント
- 復旧コードと秘密の質問を持つ**ローカルアカウント**。
- **セッション確認**：保存済みセッションでアプリを開くと、Stellio がアカウントの確認を求めます。
- **閲覧専用のゲストアカウント**：ライブラリ、プリンター、在庫を安全に共有できます。
- PC では、Windows アプリへのブラウザアクセスはブロックされます（内部トークン）：アプリのウィンドウを使ってください。

## 複数の Stellio インスタンス
- ローカルネットワーク上の他のインストールは**検出**され、ワンクリックで追加できます（そのローカルキーを入力）。
- 別のインスタンスへ、選んだフォルダーに**ファイルを送信**。
- ダッシュボードにインスタンスのステータスウィジェット。

## 通知
- ネイティブの **Windows** 通知、**ブラウザ**通知（Pi、モバイル）。
- **プッシュ**：ntfy、Telegram、Discord、webhook。ウィンドウを閉じていても届きます（印刷完了、失敗、メンテナンス、在庫）。

## ホームオートメーション
- **MQTT / Home Assistant**：状態の公開と自動検出。「Stellio」MQTT デバイスとセンサー。

---
<sub>🌍 [🇫🇷 Français](fr-Remote-Access) · [🇬🇧 English](en-Remote-Access) · [🇩🇪 Deutsch](de-Remote-Access) · [🇪🇸 Español](es-Remote-Access) · [🇵🇹 Português](pt-Remote-Access) · [🇮🇹 Italiano](it-Remote-Access) · [🇨🇳 中文](zh-Remote-Access) · [すべての言語](Home)</sub>
