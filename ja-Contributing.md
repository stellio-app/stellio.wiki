> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · **貢献する** · [更新履歴](ja-Changelog)

# 貢献する

貢献を歓迎します。🎉

1. リポジトリを **Fork** します。
2. ブランチを作成します：`git checkout -b feature/MyFeature`。
3. コミットします：`git commit -m "Add MyFeature"`。
4. プッシュします：`git push origin feature/MyFeature`。
5. **Pull Request** を開きます。

ルール：既存のスタイルに従う、フランス語または英語でコメントする、可能なら Windows でテストする、ドキュメントを更新する。新しい UI 文字列は**8 つすべての言語ファイル**に追加してください。

## 技術
| コンポーネント | 技術 |
|---|---|
| バックエンド | Python 3.8+、Flask、Waitress |
| フロントエンド | HTML5、CSS3、素の JavaScript（ビルド不要） |
| データベース | SQLite（WAL モード） |
| デスクトップ | pywebview（Windows、macOS）/ ブラウザ（サーバー） |
| 3D | PyRender、numpy CPU ラスタライザー、Three.js |
| メッシュ | trimesh、pymeshfix、shapely、rectpack |
| AI | Ollama（ローカル） |
| ネットワーク | paho-mqtt、smbclient、requests |
| 暗号化 | cryptography（AES） |

## リポジトリ構成
```
stellio/
├── main.py            Flask コア：データベース、認証、ライブラリ、プリンター、AI、起動
├── modules/           main.py から分離した機能（print_session、timelapse、quote_portal など）
├── interface/         index.html、script.js、style.css、management.js（素の JavaScript）
├── packaging/         launcher.py、Windows インストーラー（.iss）、macOS 権限
├── languages/         翻訳（8 言語）と changelog.json
├── tests/  tools/     pytest テスト、メンテナンスツール
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      Raspberry Pi / Linux のインストール
└── stellio-lxc.sh     Proxmox LXC のインストール
```
モジュールは、使用する `main.py` のサービス（`_REQUIRED`）、自身のルート（`_ROUTES`）、`init` 関数を宣言します。公開前のチェック：`python -m pytest tests -q`。

## セキュリティとプライバシー
- Stellio は**ローカルファースト**です：既定では何も収集・送信されません。唯一の例外（有効にした場合のみ）：サーバー版のオンライン AI。
- コードや設定ファイルはブラウザから到達できず、API はセッションと CSRF で保護され、ゲストは閲覧専用で、秘密情報は暗号化されます。
- 各バージョンには `.sha256` チェックサムが付き、内蔵アップデーターが検証します。

## ライセンス
**GNU AGPL v3**：Stellio をコピー、変更、配布できます。変更した場合、またはネットワークサービスとして提供する場合は、同じライセンスでソースコードを公開する必要があります。

## パートナーシップと謝辞
Stellio は **TigerTag**（[tigersystem.io](https://tigersystem.io)）の公式インテグレーションパートナーです。Ollama、Flask、Three.js、trimesh、Spoolman、そしてメイカーコミュニティに感謝します。☕ 支援：[Ko-fi](https://ko-fi.com/E6J828RYVD)。

---
<sub>🌍 [🇫🇷 Français](fr-Contributing) · [🇬🇧 English](en-Contributing) · [🇩🇪 Deutsch](de-Contributing) · [🇪🇸 Español](es-Contributing) · [🇵🇹 Português](pt-Contributing) · [🇮🇹 Italiano](it-Contributing) · [🇨🇳 中文](zh-Contributing) · [すべての言語](Home)</sub>
