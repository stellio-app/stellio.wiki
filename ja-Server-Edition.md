> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · **サーバー版** · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# サーバー版

**サーバー版**は、Linux（Raspberry Pi、VM、LXC、Docker）上、または `STELLIO_HEADLESS=1` を指定したときに有効になります。Windows と macOS はデスクトップアプリのままです。Stellio はバックグラウンドで動作し、ブラウザから使います：`http://<ip>:5000`。

## Raspberry Pi / Linux
要件：Raspberry Pi 4 または 5 を推奨、**64 ビット**の Raspberry Pi OS。

`install-pi.sh` は、システム依存パッケージ（`ffmpeg`、`unrar`、3D レンダリングライブラリ）、専用の Python 環境、起動時に開始してクラッシュ時に再起動する `stellio` **systemd サービス**をインストールします。

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
メモリが少ない場合は、Python 依存パッケージのインストールが失敗するときにスワップを増やし、スクリプトを再実行してください。

## Proxmox VE（LXC コンテナ）
`stellio-lxc.sh` スクリプトは**既定**または**詳細**設定（CTID、コア数、RAM、ディスク、ブリッジ、VLAN、DHCP または固定 IP、ストレージ、マウントするホストフォルダー）を提示し、続いて：
- **非特権 Debian 12** コンテナを作成します（2 コア、RAM 2 GB、ディスク 32 GB、起動時に自動開始）；
- `install-pi.sh` で Stellio をインストールします；
- アドレス `http://<コンテナのIP>:5000` と root パスワードを表示します。

```bash
pct exec <CTID> -- update-stellio              # 更新
pct exec <CTID> -- journalctl -u stellio -f    # ログ
```
- **非対話モード**：変数 `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1`（一覧はスクリプトの先頭）。
- **ストレージ**：`var_choose_storage=1`、`var_storage`、`var_template_storage`。
- スクリプトの**言語**：`var_lang=ja`（fr、en、de、es、pt、it、zh、ja）。
- **ソース**：このコンテナでは **SMB/NFS** 共有のみが提示されます。`var_mount=/host:/mnt/models` を指定すると「ローカルフォルダー」も許可されます。設定：`/etc/systemd/system/stellio.service.d/sources.conf`（`STELLIO_ALLOWED_SOURCE_TYPES`）。

## 保護機能（1.0.7）
`install-pi.sh` は次を設定します：
- **毎分のチェック**（`stellio-watchdog`）：Stellio が応答しなくなったら再起動（チェック 3 回連続失敗、起動後 3 分の猶予）、停止していれば起動、IP アドレスを失ったらネットワークを再起動、ディスクの空きが 300 MB 未満ならログと apt キャッシュを削除；
- 再起動を**決して諦めない**サービス；
- **CPU 75%**、**RAM 75%（減速）/ 85%（ハードリミット）**の上限、低優先度、メモリ不足時は Stellio を最初に犠牲にする；
- ログを **100 MB** に制限。

チェックの介入記録：`journalctl -t stellio-watchdog`。既存のコンテナは `update-stellio` ですべてを受け取れます。

## サーバー版の特徴
- ☁️ 任意の**オンライン AI**（[人工知能](ja-AI) を参照）。
- 📥 **スライサープロファイル**：Stellio は PC 上のスライサーを見ることができず、スライサーのクラウド（Orca Cloud、Bambu Cloud など）にも接続しません。プロファイルをエクスポートし（OrcaSlicer：ファイル → エクスポート → プリセットバンドルをエクスポート）、*設定 → マイスライサープロファイル* でインポートするか、**監視対象のプロファイルフォルダー**（Syncthing、ネットワーク共有、scp など）を使ってください。
- 🐯 **TigerTag**：メールとパスワードによる公式サインイン。Google アカウントの場合は、まず TigerTag アプリの「パスワードを忘れた場合」でパスワードを設定してください。代替手段：TigerTag Studio のデータフォルダーをサーバーにコピー。
- アップデート後、ブラウザは自動的に再読み込みされます。

## 環境変数
| 変数 | 用途 |
|---|---|
| `STELLIO_HEADLESS` | サーバーモードを強制 |
| `STELLIO_PORT` | ポート（既定 5000） |
| `STELLIO_SERVER_URL` | サーバーの公開アドレス |
| `STELLIO_DATA_DIR` | データフォルダー |
| `STELLIO_ALLOWED_SOURCE_TYPES` | 許可するソースの種類（`folder,smb,nfs`） |
| `STELLIO_START_MINIMIZED` | 最小化して起動 |
| `STELLIO_NO_AUTO_INSTALL` | モジュールの自動インストールを無効化 |

---
<sub>🌍 [🇫🇷 Français](fr-Server-Edition) · [🇬🇧 English](en-Server-Edition) · [🇩🇪 Deutsch](de-Server-Edition) · [🇪🇸 Español](es-Server-Edition) · [🇵🇹 Português](pt-Server-Edition) · [🇮🇹 Italiano](it-Server-Edition) · [🇨🇳 中文](zh-Server-Edition) · [すべての言語](Home)</sub>
