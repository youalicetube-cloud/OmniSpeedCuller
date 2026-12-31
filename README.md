# OmniSpeedCuller（オムニスピードカラー） v7.97

**Windows 11 向け 高速写真・動画選別／書庫センター独立起動／RAW+JPG連動／一括リネーム＆リサイズ支援アプリ**

OmniSpeedCuller（オムニスピードカラー）は、大量の撮影カットや動画・音楽ファイルを机上で手早くさばくための、Windows向けオールインワン・デスクトップスイートです。単なる画像ビューワにとどまらず、選別（カリング）、見比べ、カラー確認、外部現像ソフトへの受け渡し、書庫内編集、SNS投稿準備、印刷物作成までをひとつの作業環境にまとめています。

> **AI 開発クレジット**
> **このアプリは Gemini のスキルを使って設計・実装・検証まで制作した 100% AI 製のアプリです。**

---

## 主な機能（日本語）

### 選別・一覧・ファイル管理
* 撮影日時差（しきい値調整可）や連番をもとにした連写グループの自動まとめと、折りたたみ・展開・色分け表示
* 日付範囲・カメラ機種・レンズ名・サブフォルダ再帰対応の高度検索（内蔵進捗バー・中止対応・右クリック対象フォルダ優先）
* RAW＋JPG/HEIFのペア連動、レーティング（0〜5）、投稿待ちフラグ、未選択起動・複数フォルダ追加・D&D・`{folder}` 連番・順次リネーム対応の一括リネーム（プレビュー＆Undo付き）、隔離領域（`.osc_trash/`）を備えたアプリ内ゴミ箱
* 実フォルダを汚さない仮想ツリー、次世代の書庫形式（`.zst` / `.tar.zst` / `.br` / `.knz` / `.bcm`）の直読・展開・作成および `Kanzi64.exe` / `bcm.exe` 連携、書庫内の階層閲覧・外部ドロップ・再圧縮書き戻し、プラグイン経由の `.psd` デコード対応

### ビューワ・比較・動画＆音楽プレイヤー
* 左右2枚比較（シンクロズーム、1枠目ロック、片側差し替え時のズレ抑制）とEXIF向き補正・フィット／等倍表示
* インラインの文字入れ・モザイク・ぼかし（回転時の逆回転ハンドル判定補正、`/n` 改行・幅折り返し・縁取り／影余白拡張に対応）、動画からのフレーム切り出し、2行コントロールバー＋3D LUT（`.cube`）プレビュー
* ミニプレイヤー・再生リスト・動画の音声のみ再生・電光掲示板風タイトル表示（曲切替時のウィンドウ位置維持）

### 加工・外部現像連携・制作＆SNS支援
* Luminar Neo、Lightroom Classic / Lightroom、Capture One、DxO PhotoLab、ON1 Photo RAW との共通連携と「外部ツールパス」タブでの一元管理
* 倍率・長辺・幅高指定のリサイズ保存（D&D・サブフォルダ即取込・視認性統一）と、任意の `.onnx` モデルを組み合わせたAI超解像オプション
* X投稿支援（文字数カウント・ハッシュタグ整理・長文画像化）、ズーム速度調整付きショート動画生成、ジグソーパズル風画像生成、名刺・カード作成とプレビュー付き印刷

### 常駐ランチャー・設定・運用設計
* メイン・しおり・音楽・動画・一括リネーム・設定へ飛ぶ6入口サークル型クイックランチャー（押しピン固定、左ドラッグ移動、N均等円周配置、スキンJSON／プリセット、トレイメニュー同期）
* 左サイドナビゲーション型の設定ダイアログ、キャッシュ上限・スレッド数調整、専用 `venv` 起動バッチおよび `--onedir` EXE 配布構成

---

## Key Features (English)

OmniSpeedCuller is an all-in-one Windows desktop suite built for working through large photo shoots, RAW sets, videos, and audio libraries in one place. Rather than acting as a bare-bones image viewer, it combines culling, side-by-side inspection, color checks, external RAW handoff, archive editing, social publishing prep, and print layout tools under a single workflow.

### Culling, Browsing & File Operations
* Automatic burst grouping by timestamp delta (configurable threshold) or sequence numbers, with collapsible stacks and state color-coding
* Advanced search across date ranges, camera models, lenses, and recursive subfolders, complete with an embedded progress bar, cancel control, and right-click target folder priority
* RAW+JPG/HEIF pair linking, star ratings (0-5), post-queue flags, batch rename with preview, undo, empty-start launch, multi-folder D&D, `{folder}` tokens, and sequential folder rename, plus an in-app trash quarantine (`.osc_trash/`)
* Virtual folder trees without moving source files, next-generation archive support (`.zst`, `.tar.zst`, `.br`, `.knz`, `.bcm` with `Kanzi64.exe` / `bcm.exe` integration), hierarchical archive browsing with external drag-and-drop and repack-on-edit, plus plugin-backed `.psd` decoding

### Viewer, Comparison & Media Playback
* Dual-image comparison with synced zoom, slot-1 locking, and offset stabilization on single-slot swaps, alongside EXIF orientation, fit, and 1:1 views
* Inline text, mosaic, and blur edits (with inverse-rotation handle hit-testing, `/n` line breaks, text wrapping, and stroke/shadow padding), video frame extraction, a two-row video control bar, and live 3D LUT (`.cube`) previews
* Mini music player, playlists, audio-only playback from video files, and a marquee title display that preserves window position across track changes

### Editing, RAW Handoff, Creation & Sharing
* Shared integration for Luminar Neo, Lightroom Classic / Lightroom, Capture One, DxO PhotoLab, and ON1 Photo RAW, centralized under an External Tool Paths tab
* Resize-and-save by scale, long edge, or dimensions (with D&D, immediate subfolder ingestion, and unified checkbox contrast), plus optional `.onnx` upscaling when external models are provided
* X publishing helpers (character counts, tag grouping, long-text image export), short-video generation with zoom-speed controls, jigsaw-style image effects, and business/photo card layout with print preview

### Quick Launcher, Settings & Packaging
* Six-entry circular quick launcher (main, bookmarks, music, video, Batch Rename, settings) with pin locking, drag-to-move, equal circular spacing, skin JSONs/presets, and tray menu sync
* Sidebar-navigated settings dialog, configurable cache/thread limits, isolated `venv` launcher scripts, and `--onedir` EXE packaging

---

## 1. 動作環境（2段階スペック表）

| 区分 | 最低動作スペック（軽量・省エネ動作） | 快適動作スペック（実用フル活用） |
| :--- | :--- | :--- |
| **OS** | Windows 10 / 11 (64bit) | Windows 10 / 11 (64bit) |
| **CPU** | 4コア以上の x64 プロセッサ | 6〜8コア以上のマルチコア CPU（上限8スレッド制限対応） |
| **メモリ (RAM)** | 8GB 以上（キャッシュ上限 1GB 設定推奨） | 16GB 以上（キャッシュ上限 既定 2GB・高速モード時 4096 MB 目安／上限 8192 MB クランプ） |
| **GPU** | DirectX 11 / OpenGL 3.3 対応内蔵GPU | DirectX 11 / OpenGL 3.3 対応 GPU（内蔵GPUで十分動作） |
| **ストレージ** | SSD 推奨（空き容量 1GB 以上＋作業領域） | 高速 SSD / 外付け SSD・HDD |
| **必須ランタイム** | Python 3.10〜3.12（専用 venv 自動構築） | 同左（EXE 配布版は Python インストール不要） |

---

## 2. 起動方法 ＆ 配布用 EXE の作成・運用（v7.97）

1. **EXE 配布版での利用（推奨）**
   * 配布 ZIP を解凍したフォルダ内の実行ファイル（`dist\OmniSpeedCuller\OmniSpeedCuller.exe` 等）からそのまま起動できます。
2. **初回起動（Python 版・開発元環境）**
   * `起動.bat` をダブルクリックすると専用 `venv` を自動構築して起動します。単体確認は `独立ビューワ単体起動.bat` をご利用ください。
3. **次世代の書庫形式を含む書庫関連付け（`.zip` / `.7z` / `.rar` / `.tar` / `.lzh` / `.cab` / `.zst` / `.tar.zst` / `.br` / `.knz` / `.bcm`）＆ 単独起動**
   * `archive_ext_codecs.py` / `archive_assoc_helper.py` による `ProgId`・`DefaultIcon`・`OpenWithProgids` 登録および解除連動、設定での関連付け集約に対応しています。Windows 11 の既定アプリ（`UserChoice`）は必要に応じて「設定 → アプリ → 既定のアプリ」で確定してください。
4. **Windows SmartScreen 警告**
   * 未署名配布版の初回起動時に表示される場合は、「詳細情報」→「実行」を選択してください。

---

## 3. 外部 AI 超解像モデル（`.onnx`）＆ 64bit 書庫 DLL の公式入手先案内

* **外部 AI 超解像モデル（`models/`）**：GitHub の `xinntao/Real-ESRGAN` 公開リリースや Hugging Face 上の ONNX モデルを配置。
* **64bit アーカイバ DLL・CLI（`plugins/archives/`）**：[7-Zip 公式サイト](https://www.7-zip.org/) の `7z.exe` / `7z.dll` / `7z.sfx`、または [RarLab 公式配布ページ](https://www.rarlab.com/) の 64bit 版 `unrar64.dll`。

---

## 4. 開発クレジット ＆ 免責事項・ライセンス表記

* **開発クレジット**：**このアプリは Gemini のスキルを使って制作した 100% AI 製のアプリです。**
> **フリーソフト宣言**：本アプリはフリーソフトウェア（無料公開）です。個人・商用を問わず無償でご利用いただけます。
* **免責事項**：本ソフトウェアの使用によって生じたデータの損失・損害について、開発者は一切の責任を負いません。大切な撮影データは必ずバックアップの上でご利用ください。
* **使用 OSS ライセンス**：PySide6 (LGPL v3.0) / NumPy (BSD 3-Clause) / Pillow (HPND) / OpenCV (Apache 2.0) / rawpy (MIT / LGPL-2.1) / Send2Trash (BSD 3-Clause) / qrcode (BSD 3-Clause)