> 🇯🇵 [ホーム](ja-Home) · **インストール** · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# インストール

| プラットフォーム | ファイル／方法 | モード |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | デスクトップアプリ |
| 🪟 Windows ポータブル | `Stellio-v<version>-portable-win64.zip` | デスクトップアプリ（インストール不要） |
| 🍎 macOS | `.dmg`（Apple Silicon `arm64` または Intel `x86_64`） | デスクトップアプリ |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | デスクトップアプリ |
| 🍓 Raspberry Pi / Linux | `install-pi.sh` | サーバー（ブラウザ） |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | コマンド 1 つで LXC コンテナ |
| 📲 Android | コンパニオン APK | [リモート／モバイルアクセス](ja-Remote-Access) を参照 |

すべてのファイルは [Releases](https://github.com/stellio-app/stellio/releases) ページにあり、それぞれ `.sha256` チェックサムが付いています。

## Windows

1. Releases からインストーラーをダウンロードします。
2. `Stellio-Setup-<version>.exe` を実行します。
3. 完了です。

**ポータブル版**：好きな場所（ディスク、USB メモリ）に展開して `Stellio.exe` を実行します。データは実行ファイルの隣の `data` フォルダーに保存されます（`portable.flag` ファイルは残してください）。

> ⚠️ インストーラーは**コード署名されていません**。Windows SmartScreen が警告を表示することがあります。必要に応じて `.sha256` を確認してください。内蔵アップデーターはインストール前に検証します。

## macOS

`.dmg` を開き、Stellio を「アプリケーション」にドラッグします。お使いの Mac に合うファイルを選んでください：`arm64`（M1、M2、M3…）または `x86_64`（Intel）。ビルドは公証されていません。初回起動時は右クリック → **開く**。

> 画面が白いままの場合：ポート 5000 が macOS の「AirPlay レシーバー」に使われている可能性があります。その場合、Stellio は自動的に別の空きポートを選びます。[トラブルシューティング](ja-Troubleshooting) を参照してください。

## Linux（AppImage）

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
AppImage にはアップデート情報（`.zsync`）が含まれています。

## Raspberry Pi / Linux サーバー

**ヘッドレスサーバー**モード：Stellio はバックグラウンドで動作し、ブラウザから使います。詳細は [サーバー版](ja-Server-Edition) を参照してください。

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

**Proxmox ホストのシェル**で：
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
詳細は [サーバー版](ja-Server-Edition) を参照してください。

## アップデート

- **デスクトップ**：Stellio は GitHub で新しいバージョンを検出し、`.zip` パッチを適用します（Windows、macOS、Linux で同じ仕組み）。ダッシュボードの「アップデート」ウィジェットからアップデート画面を開けます。
- **サーバー**：同じ自動アップデート、または `update-stellio`（LXC コンテナ）／`./install-pi.sh`（Raspberry Pi）。
- 各バージョンの初回起動時に、不足しているモジュール（PDF 見積、表計算のインポート、通知など）が自動でダウンロードされます。

---
<sub>🌍 [🇫🇷 Français](fr-Installation) · [🇬🇧 English](en-Installation) · [🇩🇪 Deutsch](de-Installation) · [🇪🇸 Español](es-Installation) · [🇵🇹 Português](pt-Installation) · [🇮🇹 Italiano](it-Installation) · [🇨🇳 中文](zh-Installation) · [すべての言語](Home)</sub>
