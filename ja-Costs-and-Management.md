> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · **コストと管理** · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# コストと管理

[![「管理」画面（顧客向け見積）](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/management.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/management.png)

## 印刷コストの計算
材料、電気代、機械の摩耗（時間あたり）、固定費、利益率（%）、数量：単価と合計を 1 円単位まで正確に計算します。
- **既定の利益率**は *設定 → 印刷の価格設定* で一度設定します。履歴ではコストの隣に**販売価格**が表示され、統計は実コストを使い続けます。
- **プロジェクトコスト**：プロジェクト内のすべてのファイルに同じ計算を適用。
- **スマートプラグ**：実測電力が電気代の見積に置き換わります。
- 印刷の **CO₂ フットプリント**（材料 + 電力）。

## PDF 見積
計算ツールから生成：顧客、品名、メモ；設定可能なヘッダー（氏名/会社名、ロゴ、住所、電話、メール、ウェブサイト、税番号）とフッターの法的表示。見積はすべて保存され（PDF コピー）、**見積**ウィジェットで閲覧できます。

## 「管理」画面
*コスト、見積、請求機能を有効にする* にチェックを入れると表示されます：
- **顧客向け見積**：**追跡リンク**で、顧客がオンラインで見積を確認・承諾・辞退できます。承諾すると印刷タスクが作成され、手付金の情報が表示されます。**Stellio は支払いを一切処理しません。**リンクは常に外部向けです。リモートアクセスがオフの場合、画面がワンクリックでの有効化を提案します。
- **会計**：月次 ZIP エクスポート（書類の CSV、請求書 PDF、月ごとの合計）。
- **完成品の在庫**：アラートのしきい値と補充（タスクを手動または自動で作成）。

## 工房
- **注文キュー**：実利益、顧客台帳、支払い、手付金の請求書とクレジットノート、SMTP メール、CSV エクスポート。
- 注文ごとの公開**顧客向け追跡ページ**（アカウント不要）：価格、利益、社内メモは決して表示されません。
- **スマート割り当て**：Stellio が各タスクに最適なプリンター（空き、材料の装着状況、キュー）を提案します。**印刷を自動で開始することは決してありません。**
- 通知とプッシュによる**日次または週次の要約**（タスク、遅延、エネルギー、スプール、請求書、在庫）。
- ペアリング済みインスタンスへの**スライサープロファイルの共有**。

## レポート
- **信頼性**：プロファイル、材質、プリンター、スプールごとの成功率と失敗コスト。
- 前月と比較できる**月次レポート**。PDF でエクスポート可能。
- 履歴から共有できる**印刷レポート**（PNG 画像）。
- スマートプラグごとの実際の**エネルギー**。

[![統計](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/stats.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/stats.png)

---
<sub>🌍 [🇫🇷 Français](fr-Costs-and-Management) · [🇬🇧 English](en-Costs-and-Management) · [🇩🇪 Deutsch](de-Costs-and-Management) · [🇪🇸 Español](es-Costs-and-Management) · [🇵🇹 Português](pt-Costs-and-Management) · [🇮🇹 Italiano](it-Costs-and-Management) · [🇨🇳 中文](zh-Costs-and-Management) · [すべての言語](Home)</sub>
