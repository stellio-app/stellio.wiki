> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · **フィラメント** · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# フィラメント

## 在庫のソース
| ソース | 詳細 |
|---|---|
| **Spoolman** | ネットワーク上で自動検出。Stellio は消費量を Spoolman に**書き込みません**（二重カウントを防止）。 |
| **手動** | 手入力のスプール、Excel/CSV のインポート。 |
| **TigerTag** | NFC/RFID による識別。メールとパスワードでサインイン（保持されるのは暗号化トークンのみ）、または TigerTag Studio のセッションを再利用。**読み取り専用。** |
| **OpenPrintTag** | オープンな NFC タグ規格：`.bin` ファイルのインポート/エクスポート、Android アプリでの読み書き、消費重量を常に最新に保持。 |
| **Bambu AMS / Creality CFS** | スロットの読み取り。 |

**Open Filament Database**：ブランド、材質、色でスプールを検索し、ワンクリックで作成できます（重量、直径、密度は入力済み）。

## 日常の使い方
- スライサーへ送信時の**自動消費**。互換性チェック付き（材料は足りる？）。
- 起動時の**在庫不足アラート**、調整可能なしきい値、「要発注」チェックボックスと購入リンク。
- **スプールの再購入**：まずメーカー公式ショップ（Arianeplast、Bambu Lab、Polymaker、eSUN、Sunlu など）、次に一般のショップ。サイトが対応していれば在庫を自動確認します。
- **乾燥**：記録、材質ごとの状態（乾燥済み / 要乾燥）、推奨温度と時間、リマインダー。
- **スプールシート**：印刷回数、グラム数、コスト、未追跡の差分。

## 計量と予測
**フィラメントの計量と予測**ブロックは、1 日あたりの消費量から各スプールの**使い切り日**を推定します。
- 残量は手動計量または TigerTag から取得します。
- TigerTag の重量は**予測にのみ**使われます：**まもなく無くなる**スプール（14 日以内）だけがここに表示されます。それ以外は在庫一覧にあります。
- 手動計量フォームは常に利用できます。

[![フィラメント在庫と「フィラメントの計量と予測」ブロック](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/filament.png)

## 消費予測
お気に入りに対して在庫が足りないとき、ライブラリに**補充の警告**を表示できます。

---
<sub>🌍 [🇫🇷 Français](fr-Filament) · [🇬🇧 English](en-Filament) · [🇩🇪 Deutsch](de-Filament) · [🇪🇸 Español](es-Filament) · [🇵🇹 Português](pt-Filament) · [🇮🇹 Italiano](it-Filament) · [🇨🇳 中文](zh-Filament) · [すべての言語](Home)</sub>
