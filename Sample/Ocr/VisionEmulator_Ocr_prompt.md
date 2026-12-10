# サンプルプロンプト・設計ガイド：VisionEmulator_Ocr（液晶・銘板・ロット印字 OCR）

> **生成AI**: Antigravity  
> **対象製品**: VisionAddIn_Ocr × Monaca VisionEmulator  
> **対応コマンド**: `Vis_Ocr`

---

## 1. サンプル概要

本サンプルは、実機カメラ・照明・不良ワークがない環境でも **Monaca VisionEmulator** の仮想カメラ（HTTP MJPEG / Snapshot、Port `18106`）と Excel の **VisionAddIn_Ocr** を連携させ、**液晶・銘板・ロット印字 OCR**（`Vis_Ocr`）および証跡画像自動貼付（`Cam_PasteToCell`）を一気通貫で動作確認するためのサンプル 3 点セットです。

---

## 2. 同梱ファイル構成

| ファイル名 | 役割 | 文字コード / 形式 |
| :--- | :--- | :--- |
| `VisionEmulator_Ocr.csv` | VisionEmulator（Port `18106`）連携用マクロスクリプト | Shift-JIS (CP932) + CRLF |
| `VisionEmulator_Ocr_Sample.xlsx` | Excel 実行用ブック（`使い方` シート ＋ `EmuOcr` 実行シート） | Excel ブック（`.xlsx`） |
| `VisionEmulator_Ocr_prompt.md` | 本ドキュメント（サンプル設計・実機レス再現ガイド） | UTF-8 with BOM + CRLF |
| `Vision_Ocr.vemu.xml` | VisionEmulator 仮想カメラ定義（`Vision_Ocr_Cam` / `NameplateOcrTarget` / Port `18106`） | UTF-8 XML |

---

## 3. 収録コマンド・パラメータ解説

* **`Cam_Open`**: VisionEmulator のスナップショット URL（`http://127.0.0.1:18106/snapshot.png`）へ接続し、`640x480` セッションを開始します。
* **`Cam_SetROI`**: 解像度変更に強い正規化座標（`0.0〜1.0`）で対象ワークの検査領域（ROI）を登録します。
* **`Cam_Capture`**: 仮想カメラから現在フレームを 1 枚取得します（Inspect は事前に `Cam_CaptureRef` で良品基準も登録）。
* **`Vis_Ocr`**: 拡張機能固有の解析・判定・読取・計測を実行し、結果セル（F 列）へ合否・値を返却します。
* **`Cam_PasteToCell`**: 合否枠・スコア重畳済みアノテーション画像（`ANNOTATED` / `FIT`）を結果領域へ自動貼付します。
* **`Cam_Close`**: カメラ接続を安全に解放します。

---

## 4. 実行シート構成・出力仕様

* **`使い方` シート**: ActiveX 注意喚起バナー、1. サンプル基本情報、2. 動作させるための手順（STEP 1〜6）、3. `EmuOcr` 収録ステップ一覧・コマンド／パラメータ詳細解説を収録しています。
* **`EmuOcr` シート**: `C2:C3` に `START`、`D2:D3` に `Step`、2 行空けて `Row 6` から 2 行 1 ブロックでステップを配置しています。最終ステップから 2 行空けた G 列に証跡出力領域（`OutPut_Ocr_Evidence`）を配置しています。

---

## 5. 実機レス実行・再現手順（エミュレータ／模擬モード連携）

1. **Monaca VisionEmulator** を起動し、メニュー **[ファイル(F)] → [定義読込]** から同フォルダの `Vision_Ocr.vemu.xml` を読み込みます。
2. 仮想カメラ一覧で `Vision_Ocr_Cam`（Port `18106` / プリセット `NameplateOcrTarget`）を選択し、**[配信開始]** をクリックします。
3. Microsoft Excel で `VisionEmulator_Ocr_Sample.xlsx` を開き、セキュリティの警告バーが表示された場合は **[コンテンツの有効化]** をクリックします。
4. `EmuOcr` シートで **START** を実行し、F 列に正常結果が返ること、および証跡画像が貼付されることを確認します。
5. NG 再現を確認する場合は、VisionEmulator の **[ツール(T)] → [手動トリガ操作]** で **[強制 NG]** または露出・ぼけ・ノイズスライダーを操作してから再実行します。

---

## 6. カスタマイズ・応用ヒント

* 実機カメラへ切り替える場合は、`Cam_Open` のカメラ URL（`G7` セルまたは `CAM_URL` パラメータ）を実機 UVC / RTSP / HTTP URL へ差し替えるだけで同じシーケンスをそのまま本番運用できます。
* しきい値や期待値パラメータを Excel セルから変更することで、マクロを書き換えずに機種別条件へ対応できます。