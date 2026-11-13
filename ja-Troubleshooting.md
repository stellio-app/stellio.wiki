> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · **トラブルシューティング** · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# トラブルシューティング

まずは**診断**（設定 → 診断）をエクスポートし、報告用に保管してください。

## 起動時に画面が白いまま（macOS）
ポート **5000** は *AirPlay レシーバー* に使われていることがよくあります（Safari で 403）。Stellio は現在、空きポート（5001–5030）を**自動的に**選びます。それでも解決しない場合：システム設定 → 一般 → AirDrop とHandoff → *AirPlay レシーバー* をオフにします。ログ：`~/.stellio/stellio.log`（通常のレベルでは空です：デバッグモードを有効にしてください）。

## LXC コンテナに接続できなくなった
Proxmox のシェルから：
1. `pct status <CTID>`。停止していれば `pct start <CTID>`。
2. `pvesm status`：**ストレージが満杯**？ ストレージを共有している場合に最も多い原因です。
3. `pct exec <CTID> -- free -m` と `dmesg -T | grep -i "oom\|killed process"`：メモリ不足。
4. `pct exec <CTID> -- ip -4 a`：DHCP の IP が変わっていませんか？ ルーターで予約してください。
5. `pct exec <CTID> -- systemctl status stellio` と `journalctl -u stellio -n 100`。

1.0.7 以降は、自動監視が一般的なケースに対処します。`journalctl -t stellio-watchdog` を参照してください。

## サムネイルが遅い、または表示されない
- *設定 → サムネイル性能* を選びます：小さなマシンでは**エコ**。
- 非常に重いファイルは、タイムアウト後に代替サムネイルのままになります。
- アプリを使っている間は生成が一時停止します。これは正常です。

## プリンターが検出されない
- 同じネットワークにあるか確認してください（VLAN、ゲスト Wi-Fi）。
- IP アドレスとキーを使って手動で追加してください。
- Bambu Lab：LAN モードを有効にします。Klipper：Moonraker API に到達できる必要があります。

## 印刷終了時の写真がない
プリンターで*印刷終了時の写真*のチェックボックスを有効にし（AI 監視やスマートプラグと同様）、カメラが応答しているか確認してください。

## 「モジュールが見つかりません」
各バージョンの初回起動時に、Stellio は不足しているモジュールをダウンロードします。インターネット接続を確認してください。必要がない限り `STELLIO_NO_AUTO_INSTALL` は設定しないでください。

## Windows SmartScreen / macOS がアプリをブロックする
インストーラーは署名されていません。`.sha256` を確認してから、*詳細情報 → 実行* (Windows)、または右クリック → *開く* (macOS) を選びます。

## サポートを受ける
[GitHub Issues](https://github.com/stellio-app/stellio/issues)、[Discord](https://discord.gg/ySxpHvS6bd)、またはアプリ内の**提案とバグ**。次を添えてください：Stellio のバージョン、システム、再現手順、エクスポートしたログ。

---
<sub>🌍 [🇫🇷 Français](fr-Troubleshooting) · [🇬🇧 English](en-Troubleshooting) · [🇩🇪 Deutsch](de-Troubleshooting) · [🇪🇸 Español](es-Troubleshooting) · [🇵🇹 Português](pt-Troubleshooting) · [🇮🇹 Italiano](it-Troubleshooting) · [🇨🇳 中文](zh-Troubleshooting) · [すべての言語](Home)</sub>
