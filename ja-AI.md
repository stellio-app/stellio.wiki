> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · **人工知能** · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# 人工知能

## ローカル AI（Ollama）
既定では、AI は [Ollama](https://ollama.com/) で **100% ローカル**に動作します。無効にもできます。

機能：
- モデルの**自動タグ付け**と**説明文**；
- 自然言語の**セマンティック検索**；
- **造形可能性の分析**と**推奨向き**；
- **スライサープロファイルの推薦**（形状 + 成功履歴）；
- スライス前の**印刷時間の推定**；
- **失敗の監視**（ビジョンモデル）。

Ollama サーバーのアドレスは設定で指定します（`ollama_url`）：より高性能なリモートマシンを指定できます（Raspberry Pi で便利）。

## オンライン AI（サーバー版、任意）
Ollama の代わりに、**Claude**（Anthropic）、**ChatGPT**（OpenAI）、**Gemini**（Google）を**ご自身の API キー**で使えます（設定 → 人工知能）。
- キーはサーバー上で暗号化され、ブラウザには返されません。
- リクエスト（ファイル名、タグ、説明、S.O.S Print の写真）は選択したプロバイダーに送られ、お客様のキーに課金されます。
- 既定は引き続き Ollama です。

## S.O.S Print
印刷失敗の**適応型**診断：
1. 問題を説明します（各ステップで写真も添付可能）。必要なら使用した設定（温度、速度、リトラクションなど）も入力します。
2. Stellio は**一度に 1 つ**質問し（最大 4 つ）、仮説のリストをリアルタイムで絞り込みます。
3. **最終診断**を提示します。

会話は保存されます：再び開く、または解決済みにできます。

> ℹ️ 履歴で評価した「成功 / 失敗」の結果は、推薦の精度を高めます。

---
<sub>🌍 [🇫🇷 Français](fr-AI) · [🇬🇧 English](en-AI) · [🇩🇪 Deutsch](de-AI) · [🇪🇸 Español](es-AI) · [🇵🇹 Português](pt-AI) · [🇮🇹 Italiano](it-AI) · [🇨🇳 中文](zh-AI) · [すべての言語](Home)</sub>
