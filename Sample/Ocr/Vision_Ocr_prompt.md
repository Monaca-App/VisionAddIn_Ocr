# 拡張サンプルガイド：VisionAnalysis.Ocr

## 概要
銘板・液晶印字 OCR 文字認識サンプル です。同梱の `TestImages/` を使用することで、実機カメラ不要で動作検証できます。

## 同梱ファイル
* `Vision_Ocr.csv`: `VisionAnalysis.Ocr` 向けシーケンス定義
* `Vision_Ocr.vemu.xml`: `VisionEmulator` 読込用 2 ステップ回帰パック（ポート `18106`）
* `TestImages/`: 良品（`01_ok.png`）・不良（`02_ng.png`）合成テスト画像

## 実行手順
1. `Vision.exe` の「フォルダを開く」から `TestImages` フォルダを選択して撮像・判定を確認します。
2. `VisionEmulator.exe` を使用する場合は `Vision_Ocr.vemu.xml` を読み込んで配信を開始します。

## 引数補足
* `Vis_Ocr` の第 3 引数（正規表現フィルタ `MNC-[0-9]{4}[A-Z]`）は現行ホスト実装では任意予約引数として扱われます。