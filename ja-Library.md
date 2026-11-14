> 🇯🇵 [ホーム](ja-Home) · [インストール](ja-Installation) · [はじめに](ja-Getting-Started) · [ステップバイステップガイド](ja-How-To) · **ライブラリ** · [プリンター](ja-Printers) · [フィラメント](ja-Filament) · [ダウンロード](ja-Downloads) · [人工知能](ja-AI) · [コストと管理](ja-Costs-and-Management) · [リモート／モバイルアクセス](ja-Remote-Access) · [サーバー版](ja-Server-Edition) · [設定とデータ](ja-Settings-and-Data) · [トラブルシューティング](ja-Troubleshooting) · [貢献する](ja-Contributing) · [更新履歴](ja-Changelog)

# ライブラリ

[![ライブラリ](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/library.png)

## ソースとサムネイル
- 複数のソース：ローカルフォルダー、ファイル、SMB/NFS 共有。
- **3D サムネイルを自動生成**（PyRender、または CPU のフォールバックレンダラー）。ホバーで拡大プレビュー。
- 生成は、アプリを使い始めるとすぐ**一時停止**し、その後再開します。
- **サムネイル性能**設定：自動 / エコ / 標準 / 高速。
- 形式：STL、3MF（マルチプレートや PrusaSlicer 含む）、OBJ、STEP/STP、PLY、AMF（読めないスライサー向けには STL に変換）、およびそのまま参照できるアーカイブ（ZIP、RAR、7z、TAR）。

## 整理する
- 色付きの**タグ**。AI による自動タグ付けにも対応。複数ファイルにワンクリックでタグ付け。
- **お気に入り**、詳細フィルター（種類、サイズ、重量、印刷状況）、**保存済みフィルター**。
- 状況フィルター：「スライサーへ送信済み」「印刷済み」「成功済み」「失敗済み」。
- **「フィラメント在庫」フィルター**：手持ちのスプールで印刷できるファイルだけを表示。
- 並べ替え、検索、フィルターはアプリを開き直しても**記憶**されます。
- **「近日印刷」**キュー。並べ替え可能で、スライサーへ送信できます。
- **一括リネーム**（検索/置換、接頭辞、接尾辞、連番）。プレビュー付き。
- **削除の取り消し**（`Ctrl+Z`）：5 分間の一時ごみ箱による。タグ、プロジェクト、ソースにも対応。
- サムネイルの周りの**緑／赤のハロー**：印刷に成功したファイルは緑、失敗したものは赤（ギャラリー表示・詳細表示）。
- **印刷済み**（ファイルの ⋯ メニュー）：他の場所で行った印刷を手動で記録します。プリンター、設定（スライサーのプロファイル）、スプールを選び、**成功**または**失敗**を押します。ファイルは「成功済み」／「失敗済み」フィルターに入り、右クリックの詳細にもプリンター・設定・スプールが表示されます。
- 高速選択：`Shift+クリック` で範囲選択、矢印キー + `Enter`。
- **重複検出**（完全一致および形状が近いもの）。
- **モデルの出典**：元リンク、作者、ライセンス、メモ、ダウンロード日。
- エクスプローラーから 3D ファイルを**ドラッグ＆ドロップ**。ブラウザ経由でも可能。

[![サムネイルの緑（成功）と赤（失敗）のハロー](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/library-halo.png)

[![「印刷済み」：プリンター・設定・スプール](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/ja/already-printed.png)

## 検索
- 通常の検索と **AI セマンティック検索**（「〜用のホルダーを探しています」）。最近の検索も記憶。
- **スマートコレクション**。

## プロジェクト／アセンブリ
1 つの物体のために複数のファイルをまとめます。
- **マルチプレート** 3MF：プロジェクトに追加するとプレートごとに 1 つの 3MF に分割されます（6 プレート = 6 ファイル）。隠しフォルダーに保存されます。
- ファイルの ⋯ メニューの**「プレートを分割」**操作。
- プロジェクトカード：サムネイルをクリック = 3D ビューアー；「すべて / 進行中 / 完了」フィルターは記憶されます；ボタン 1 つで**プロジェクトコスト**。

[![プロジェクト](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/projects.png)

## 3D ビューアーとツール
- **3D ビューアー**（Three.js、オフラインで動作）。プレート間の移動に対応。
- **ベッド自動配置**（rectpack、または shapely による実シルエット）。
- **メッシュ修復**（trimesh + pymeshfix）。修復前後の比較付き。
- **コンバーター** STL ↔ 3MF ↔ OBJ。
- **造形可能性の分析**（オーバーハング）と**推奨向き**。
- **整合性チェック**（破損または欠落したファイル）。
- 詳細な**統計**（形式、プラットフォーム、プロファイルの信頼性）。

[![3D ビューアー](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/ja/viewer.png)

## 履歴と写真
- 週ごとにページ分けされた**履歴**。成功/失敗の評価（AI の学習に使われます）、**ファイルを表示**と**再印刷**ボタン、プラットフォーム・結果・日付でのフィルター。
- **印刷写真ギャラリー**。印刷終了時の写真は、あとからワンクリックで*成功*または*失敗*に設定できます。
- **マイ G-code**：ファイルに紐付いた G-code、ダウンロード、**スライサーで開く**ボタン。
- ライブラリの**バックアップ**：[設定とデータ](ja-Settings-and-Data) を参照。

---
<sub>🌍 [🇫🇷 Français](fr-Library) · [🇬🇧 English](en-Library) · [🇩🇪 Deutsch](de-Library) · [🇪🇸 Español](es-Library) · [🇵🇹 Português](pt-Library) · [🇮🇹 Italiano](it-Library) · [🇨🇳 中文](zh-Library) · [すべての言語](Home)</sub>
