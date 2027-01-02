# OmniSpeedCuller（オムニスピードカラー） v7.99
**Windows 11 向け 写真・動画・音楽の選別、見比べ、書庫管理、一括リネーム＆リサイズアプリ**

大量の写真や動画・音楽を、ひとつの画面で手早く選んで整理できる Windows 用アプリです。閲覧や見比べだけでなく、RAW 現像・動画再生・音楽ミニプレイヤー、書庫の仮想閲覧、レイヤー編集、一括リネーム、印刷・カード作成までまとめて扱えます。

> **AI 開発クレジット / AI Credit**
> このアプリは Gemini のスキルを使って制作した 100% AI 製のアプリです。
> Built 100% with AI using Gemini skills.

---

## 言語切替
* アプリ内の **設定（`Ctrl+,`）** から、表示言語を日本語・英語に切り替えられます（`language\ja.json` / `language\en.json`）。
* 独立ビューワのツールバー／デッキ表示や再生リスト管理画面も言語設定に追従します。

---

## 主な機能

### 1. 選別・一覧・ファイル管理
* **高速カリング・一覧操作**：大量ファイルの選別、検索、レーティング（0〜5）、連写まとめ。
* **RAW + JPG 連動・RAW 表示**：`.arw` / `.cr2` / `.cr3` / `.nef` / `.dng` などの RAW 閲覧と現像ワークフロー連携（`rawpy` フォールバック対応）。
* **一括リネーム（`F2`）**：ルールに基づく名前の一括変更。
* **安全な削除・復元**：アプリ内ゴミ箱（`.osc_trash/`）や `Send2Trash` 連携、編集中ファイルの外部削除・移動保護。
* **キャッシュ監視**：表示・タブ・比較スロットのメモリ使用量見積もりと警告／クリア操作。

### 2. 独立ビューワ・2枚比較
* **ウィンドウ／タブ運用**：静止画は複数ウィンドウやドキュメントタブ（閉じたタブの履歴復元・並び替え対応）で管理し、動画・音楽プレイヤーは独立したシングル枠で運用。
* **左右 2 枚比較（`C`）**：ズーム／パンの同期、1 枠目ロック、100% 等倍／フィット切替、枠ごとのファイル差し替え。
* **表示補間切替**：拡大時のスムース補間とドット等倍（非補間）表示を切替（1 枚表示・2 枚比較の両対応）。
* **回転・全画面**：90° 単位の回転、全画面切替（`F11`）、動画解像度に合わせた自動全画面／サイズ調整、操作バー・カーソルの自動非表示。

### 3. 動画・音楽プレイヤー
* **動画再生デッキ**：再生／一時停止（`Space`）、コマ送り／コマ戻し、±10 秒シーク、前後動画移動、リピート（なし／1 曲／リスト）、タイムコードマーカー（`M`）。
* **3D LUT（`.cube`）プレビュー**：動画再生時の LUT 選択・強度調整とリアルタイム描画。
* **音楽ミニプレイヤー**：LED ドットマトリクス電光掲示板表示、イコライザ表示切替、プレイリスト作成・編集・リピート管理。
* **動画×音楽の連携**：動画から音声のみをミニプレイヤーで再生、曲再生中の動画自動ミュート（曲優先）、Windows ユーザー領域での音楽関連付け登録／解除。

### 4. 画像加工・注釈・出力
* **レイヤー編集**：文字追加（フォント選択、太字／斜体／下線／取消線、縁取り・背景色、回転、アーチ、不透明度、ドロップシャドウ、グラデーション）、他画像貼付。
* **秘匿加工・図形**：モザイク／ぼかし（四角・丸形、ブロック粗さ・サイズ調整）、図形（矩形・楕円・矢印・吹き出し、角丸・塗色・枠色・しっぽ位置調整）。
* **配置補助・保存**：スナップガイド、微調整（`Alt`＋矢印キー／ボタン）、レイヤー確定反映、JPEG 品質・PNG 圧縮率を指定した別名保存（`Ctrl+S`）。
* **印刷・カード作成（`Ctrl+P`）**：印刷プレビュー、プリンタ設定ダイアログ、名刺・カード作成ビルダー連携。

### 5. 書庫・仮想フォルダ
* **対応書庫**：ZIP / 7z / RAR / TAR に加え、`.zst` / `.tar.zst` / `.br` / `.knz` / `.bcm` などの閲覧・展開。
* **仮想フォルダ管理**：書庫内や整理対象をツリー上で扱う仮想フォルダ運用。

### 6. 連携・ランチャー
* **外部ツール連携**：外部現像ソフトへの受け渡し、AI 超解像（ONNX / Real-ESRGAN モデル配置時）。
* **常駐ランチャー**：メイン、しおり、音楽、動画、一括リネーム、設定への素早いアクセス。

---

## 使い方
1. **EXE 版**：配布 ZIP を解凍して、`OmniSpeedCuller\OmniSpeedCuller.exe` をダブルクリックします。
2. **Python 版**：`起動.bat` を実行すると、専用の `venv` を用意して起動します。
3. **SmartScreen 警告が出たら**：「詳細情報」→「実行」を選んでください。

---

## 外部ファイルについて（`plugins/` & `models/`）
配布 ZIP には外部バイナリ（`.exe` / `.dll` / `.sfx`）や `models/`（および `*.bak`・`.launcher_sync.trigger`・個人設定 JSON）は同梱しません。非外部の補助ファイル（`archive_ext_codecs.py`、`plugins/archives/` の `.json`/`.py`、`plugins/decoders/` の `.json`）のみ同梱されます。

* **AI 超解像モデル（`models/`）**：Real-ESRGAN などの `.onnx` モデルを配置すると自動認識（別場所配置時のみ `Ctrl+,` から指定）。
* **書庫ツール（`plugins/archives/`）**：`Kanzi64.exe` / `bcm.exe` は配置で自動認識。`7z.exe` / `7z.dll` / `7z.sfx` / `unrar64.dll` 等は未検出時のみ `Ctrl+,`（設定 ＞ 外部ツールパス）から指定。
* **PSD デコーダ補助（`plugins/decoders/`）**：`psd_imagemagick.json` は配置で自動認識（`magick.exe` のパス指定が必要な環境のみ設定）。

---

## 免責・ライセンス
* **フリーソフト**：個人・商用問わず無料で使えます。大切な元データは必ずバックアップしてからお使いください。
* **OSS ライセンス**：PySide6 (LGPL v3.0) / NumPy (BSD 3-Clause) / Pillow (HPND) / OpenCV (Apache 2.0) / rawpy (MIT / LGPL-2.1) / Send2Trash (BSD 3-Clause) / qrcode (BSD 3-Clause)

---
---

# OmniSpeedCuller v7.99 (English)
**Photo, Video & Audio Culling, Comparison, Archive Management, Batch Rename & Resize App for Windows 11**

A Windows application designed to quickly browse, select, and organize large collections of photos, videos, and audio files from a single interface. Beyond viewing and side-by-side comparison, it handles RAW display and external handoff, video playback, a compact music mini-player, virtual archive browsing, layer-based annotation, batch renaming, and printing/card creation.

> **AI Development Credit**
> Built 100% with AI using Gemini skills.

---

## Language Switch
* Open **Settings (`Ctrl+,`)** inside the app to switch the UI language between Japanese and English (`language\ja.json` / `language\en.json`).
* The independent viewer toolbar, video deck, and playlist manager dynamically follow the selected language.

---

## Key Features

### 1. Culling & Library Management
* **Fast Culling & Browsing**: Rapid selection, search, star ratings (0–5), and burst grouping for large media folders.
* **RAW + JPG Pairing & RAW Display**: View `.arw`, `.cr2`, `.cr3`, `.nef`, `.dng`, and similar RAW formats with `rawpy` fallback support and external editing handoff.
* **Batch Rename (`F2`)**: Rule-based batch renaming for selected files.
* **Safe Deletion & Protection**: In-app trash (`.osc_trash/`), `Send2Trash` integration, and deletion/move protection for files currently being edited.
* **Cache Monitoring**: Estimated memory usage display across the viewer, tabs, and comparison slots, with warning notifications and manual cache clearing.

### 2. Independent Viewer & 2-Up Compare
* **Window & Tab Modes**: Open images in multiple windows or document tabs (reorderable, with closed-tab history restore), while video and music players run in dedicated single-instance windows.
* **Side-by-Side Comparison (`C`)**: Synchronized zoom/pan, slot-1 lock, 100% / fit toggle, and per-slot image replacement.
* **Interpolation Toggle**: Switch between smooth interpolation and nearest-neighbor (pixel-exact) display in both single and 2-up compare views.
* **Rotation & Fullscreen**: 90° step rotation, fullscreen toggle (`F11`), automatic fullscreen/window sizing matched to video resolution, and auto-hiding controls and cursor.

### 3. Video & Music Player
* **Video Playback Deck**: Play/pause (`Space`), frame step forward/backward, ±10s seek, previous/next video navigation, repeat modes (none / single / list), and timecode markers (`M`).
* **3D LUT (`.cube`) Preview**: Select 3D LUT files and adjust intensity in real time during video playback.
* **Music Mini-Player**: LED dot-matrix marquee title display, toggleable equalizer animation, and playlist builder/editor with repeat options.
* **Video & Music Integration**: Play audio-only from video files in the mini-player, auto-mute video audio while music is playing (music priority), and register/unregister per-user Windows audio file associations.

### 4. Editing, Annotation & Export
* **Layer Editing**: Add text layers (font selection, bold/italic/underline/strikethrough, outline, background fill, rotation, arc text, opacity, drop shadow, gradient) and image overlay layers.
* **Redaction & Shapes**: Mosaic/blur regions (rectangle or ellipse, adjustable block size and dimensions) and shapes (rectangle, ellipse, arrow, callout with corner radius, fill/stroke colors, and adjustable tail position).
* **Alignment & Saving**: Snap guides, fine nudging (`Alt` + arrow keys or buttons), layer flattening/commit, and Save As (`Ctrl+S`) with customizable JPEG quality and PNG compression.
* **Printing & Card Builder (`Ctrl+P`)**: Print preview, printer dialog, and built-in card/business card layout builder.

### 5. Archives & Virtual Tree
* **Supported Formats**: Browse and extract ZIP, 7z, RAR, TAR, as well as `.zst`, `.tar.zst`, `.br`, `.knz`, and `.bcm` archives.
* **Virtual Folder Tree**: Manage archives and collections seamlessly inside a unified virtual folder hierarchy.

### 6. External Tools & Launcher
* **Handoff & AI Upscaling**: Send files to external RAW/image editors and use AI super-resolution when ONNX / Real-ESRGAN models are placed in `models/`.
* **Quick Launcher**: Persistent entry point for quick access to the main window, bookmarks, music player, video player, batch rename, and settings.

---

## How to Start
1. **EXE Package**: Extract the distribution ZIP and double-click `OmniSpeedCuller\OmniSpeedCuller.exe`.
2. **Source Run (Python)**: Run `起動.bat` to automatically set up the dedicated `venv` and launch the app.
3. **SmartScreen Prompt**: If Windows Defender SmartScreen appears, click **More info** → **Run anyway**.

---

## External Files (`plugins/` & `models/`)
The distribution ZIP excludes external binaries (`.exe`, `.dll`, `.sfx`), `models/`, `*.bak`, `.launcher_sync.trigger`, and personal settings JSON files. Non-external helpers (`archive_ext_codecs.py`, `.json`/`.py` in `plugins/archives/`, `.json` in `plugins/decoders/`) are bundled.

* **AI Upscale Models (`models/`)**: Place `.onnx` models in `models/` for auto-detection (or register via `Ctrl+,` if placed elsewhere).
* **Archive Tools (`plugins/archives/`)**: `Kanzi64.exe` and `bcm.exe` are auto-detected when placed here. Set `7z.exe` / `rar.exe` paths in `Ctrl+,` (External Tools) only when needed.
* **PSD Decoder Helpers (`plugins/decoders/`)**: `psd_imagemagick.json` is auto-detected when placed here (set `magick.exe` path only if required).

---

## Disclaimer & Licenses
* **Freeware**: Free for both personal and commercial use. Please back up important original data before using this app.
* **OSS Licenses**: PySide6 (LGPL v3.0) / NumPy (BSD 3-Clause) / Pillow (HPND) / OpenCV (Apache 2.0) / rawpy (MIT / LGPL-2.1) / Send2Trash (BSD 3-Clause) / qrcode (BSD 3-Clause)
```[cite: 1, 2, 3, 9, 10]