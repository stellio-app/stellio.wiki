> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · **プリンター** · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# プリンター

[![プリンター](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/printers.png)

## 対応ブランド

| ブランド | モデル | 接続 |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E、X2D、P1P/P1S、P2S、A1/A1 mini、H2D/H2S/H2C | MQTT（LAN + クラウド）：監視、AMS、カメラ、SSDP 検出 |
| **Prusa** | MK4、MK3.9、MK3.5、MINI+、XL、CORE One | PrusaLink（HTTP） |
| **Creality** | K1/K2 シリーズ、Ender-3 V3、Hi | WebSocket：監視、CFS、UDP 検出 |
| **Elegoo** | Centauri Carbon 1 と 2、Saturn/Mars レジンシリーズ | SDCP（WebSocket） |
| **FlashForge** | Adventurer 5M/5M Pro、AD5X | 独自 API |
| **Klipper / Moonraker** | Klipper を搭載した任意の機器（Voron など） | HTTP：監視、アップロード、カメラ、正確な稼働時間 |
| **OctoPrint** | OctoPrint で制御される任意のプリンター | HTTP |

同じプロトコルを使う他のモデルも通常は動作します。お使いの機種が動くかどうか、GitHub で教えてください。

## プリンターを追加する
- ローカルネットワークの**自動検出**（SSDP、UDP ブロードキャスト、ターゲットを絞った探索）：見つかったプリンターはワンクリックで追加できます。
- そうでない場合は手動で入力します（種類、モデル、アドレス、アクセスキー）。
- **造形サイズ**（X、Y、Z）を設定します：部品が大きすぎる場合、Stellio は送信前に警告します。

## 監視
- 温度、進捗、ライブカメラ。カードに現在のファイルのサムネイルと名前を表示。
- 印刷時間の自動カウンター。
- **フローティング進捗ウィジェット**。「ページ先頭へ」矢印が表示されているときは、その左隣に配置されます。

## スライサー／プリンターへ送信
- 送信ウィンドウには**クイックプレビュー**（重量、推定時間）、**スプールの選択**、呼び出されたキャリブレーションがあります。
- **印刷前チェック**：乾燥が必要なスプール、研磨性フィラメント（焼入れ鋼ノズル推奨）、キャリブレーション未実施、造形サイズ、材料の残量。
- 履歴から**前回と同じ設定で再印刷**。
- **軽量な共同作業モード**：別のデバイスがファイルを見ているとき、または二重送信の前に警告します。
- 「マイ G-code」から**スライサーで開く**。
- **プリンターごとのスライサー**：各プリンターに専用の既定スライサー（OrcaSlicer、QIDIStudio、Bambu Studio など）を設定できます。送信時はそのプリンターに紐づくプロファイル（設定・フィラメント）で使用され、プロファイル一覧も切り替わります。

[![プリンターごとのスライサー](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/printer-slicer.png)

## 印刷中
- **スマートプラグ**（Shelly、Tasmota、Home Assistant）：Stellio がワット数を読み取り、実際の消費電力（kWh）とコストを記録します。
- 印刷後に記録される**実際のフィラメント消費量**。
- **印刷終了時の写真**は、印刷が **100%** に達した時点（造形物がまだベッドにある状態）で撮影され、*成功/失敗*を評価するための 1 枚だけです。
- **AI による失敗の監視**（ビジョン対応 Ollama、100% ローカル）：スパゲッティや剥がれを検知して通知し、**自動停止は決して行いません**。
- 自動**タイムラプス**（カメラ → MP4 動画、ffmpeg が必要）。
- 閲覧専用の**状況共有リンク**。

## メンテナンス
- ブランドごとのタスクによる**予知保全**。
- **消耗部品**（ノズル、プレート、ベルトなど）。在庫アラート付きで、メンテナンスタスクと連携。
- フィラメントとプリンターごとの**キャリブレーション**（流量、プレッシャーアドバンス、温度）。

---
<sub>🌍 [🇫🇷 Français](fr-Printers) · [🇬🇧 English](en-Printers) · [🇩🇪 Deutsch](de-Printers) · [🇪🇸 Español](es-Printers) · [🇵🇹 Português](pt-Printers) · [🇮🇹 Italiano](it-Printers) · [🇨🇳 中文](zh-Printers) · [すべての言語](Home)</sub>
