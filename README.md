# OmniSpeedCuller（オムニスピードカラー） v7.98
**Windows 11 向け 写真・動画の整理、見比べ、書庫管理、一括リネーム＆リサイズアプリ**

大量の写真や動画・音楽を、ひとつの画面で手早く選んで整理できるWindows用アプリです。見るだけでなく、2枚並べ比べ、名前の一括変更、サイズ変更、書庫の閲覧、SNS投稿の準備までまとめて行えます。

> **AI 開発クレジット / AI Credit**
> このアプリは Gemini のスキルを使って制作した 100% AI 製のアプリです。
> Built 100% with AI using Gemini skills.

---

## 言語切替 / Language Switch
* アプリ内の **設定（`Ctrl+,`）** から、表示言語を日本語・英語に切り替えられます（`language\ja.json` / `language\en.json`）。
* Open **Settings (`Ctrl+,`)** inside the app to switch the UI language between Japanese and English (`language\ja.json` / `language\en.json`).

---

## 主な機能（日本語 / English）
* **選別・一覧・リネーム / Culling & Rename**：連写まとめ、検索、RAW+JPG連動、レーティング（0〜5）、一括リネーム（`F2`）、アプリ内ゴミ箱（`.osc_trash/`）。
* **ビューワ・比較 / Viewer & Compare**：左右2枚比較（`C`）、向き補正、文字入れ・モザイク、動画・音楽再生。
* **書庫・仮想フォルダ / Archives & Virtual Tree**：ZIP / 7z / RAR / TAR や次世代書庫（`.zst` / `.tar.zst` / `.br` / `.knz` / `.bcm`）の閲覧・展開、仮想フォルダ管理。
* **加工・連携 / Edit & Handoff**：リサイズ保存、LUT プレビュー、外部現像ソフト連携、名刺・カード作成と印刷（`Ctrl+P`）。
* **常駐ランチャー / Quick Launcher**：画面の入口からメイン・しおり・音楽・動画・一括リネーム・設定へすぐ移動できます。

---

## 使い方 / How to Start
1. **EXE 版 / EXE Package**：配布 ZIP を解凍して、`OmniSpeedCuller\OmniSpeedCuller.exe` をダブルクリックします。
2. **Python 版 / Source Run**：`起動.bat` を実行すると、専用の `venv` を用意して起動します。
3. **SmartScreen 警告が出たら / SmartScreen Prompt**：「詳細情報」→「実行」を選んでください。

---

## 外部ファイルについて / External Files (`plugins/` & `models/`)
配布 ZIP には `plugins/` と `models/`（および `*.bak`・`.launcher_sync.trigger`・個人設定 JSON）は入っていません。必要なものだけ各自で用意してください。

* **AI 超解像モデル（`models/`）**：Real-ESRGAN などの `.onnx` モデルを配置。
* **書庫ツール（`plugins/archives/`）**：7-Zip の `7z.exe` / `7z.dll` / `7z.sfx` や `unrar64.dll` などを配置。

---

## 免責・ライセンス / Disclaimer & Licenses
* **フリーソフト / Freeware**：個人・商用問わず無料で使えます。大切な元データは必ずバックアップしてからお使いください。
* **OSS ライセンス**：PySide6 (LGPL v3.0) / NumPy (BSD 3-Clause) / Pillow (HPND) / OpenCV (Apache 2.0) / rawpy (MIT / LGPL-2.1) / Send2Trash (BSD 3-Clause) / qrcode (BSD 3-Clause)