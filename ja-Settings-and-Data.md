> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · [ライブラリ](ja-Library) · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · **設定とデータ** · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# 設定とデータ

## 外観
- **テーマ**：ダーク / ライト / システム。既定は**ライト**で、システム（またはご自身）が求めたときだけダークになります。
- **ブランドテーマ**：Stellio、Bambu、Prusa、Voron、Creality；33 種のカラーパレット、カスタムアクセントカラー、調整可能な背景画像。
- **アクセシビリティ**：ハイコントラスト、アニメーション軽減、見えるキーボードフォーカス、文字サイズ、色覚対応モード。
- **8 言語**：fr、en、de、es、it、pt、ja、zh。
- ナビゲーションはドラッグ＆ドロップで並べ替え可能；**最後に変更した設定を元に戻せます**。

[![設定](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/settings.png)

## キーボードショートカット
| ショートカット | 操作 |
|---|---|
| `Ctrl+K` | コマンドパレット |
| `Ctrl+F` | 検索 |
| `Ctrl+N` | 新規ダウンロード |
| `Ctrl+,` | 設定 |
| `Ctrl+Z` | 直前の削除を元に戻す |
| `Alt+1-8` | クイックナビゲーション |
| `Shift+クリック` | 範囲選択 |
| `↑ ↓ ← →` + `Enter` | 移動して開く |
| `F` | お気に入り |
| `T` | タグマネージャー |
| `?` | ショートカットのヘルプ |
| `Esc` | 閉じる / 検索をクリア |

## データはどこにありますか？
| システム | フォルダー |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows ポータブル | `Stellio.exe` の隣の `data` |
| カスタム | 変数 `STELLIO_DATA_DIR` |

内容：データベース `stellio.db`（SQLite）、設定 `app_settings.json`、ログ `stellio.log`、ダウンロード済みモジュール `extra_libs`。コードはデータとは別に保管され、アップデートで触れられることはありません。

## バックアップ
- データの**完全エクスポート / インポート**（.zip）。
- スケジュール可能な**自動バックアップ**。
- 5 分間の**ごみ箱**、取り消し付きの操作ログ。
- アップデートでデータが失われることはありません。

## ログと診断
- 既定のログレベルは**警告**です。`stellio.log` ファイルは起動のたびに作り直されます。
- **デバッグモード**：設定で有効にします。次回の起動から適用されます。
- **診断のエクスポート**（設定 → 診断）：秘密情報はマスクされ、追加済みのプリンターが一覧に含まれます（種類、モデル、状態 — 名前、アドレス、キーは含まれません）。
- **Stellio の状態**ブロック：アプリ全体の状態。

## 提案とバグ
アプリ内：サイドバーの**提案とバグ**から。メッセージは GitHub の issue になり（匿名、GitHub App 経由）、返信があると「新しい返信」バッジが付きます。

---
<sub>🌍 [🇫🇷 Français](fr-Settings-and-Data) · [🇬🇧 English](en-Settings-and-Data) · [🇩🇪 Deutsch](de-Settings-and-Data) · [🇪🇸 Español](es-Settings-and-Data) · [🇵🇹 Português](pt-Settings-and-Data) · [🇮🇹 Italiano](it-Settings-and-Data) · [🇨🇳 中文](zh-Settings-and-Data) · [すべての言語](Home)</sub>
