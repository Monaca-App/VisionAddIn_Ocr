<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_Ocr - 液晶・銘板・ロット印字 OCR アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

**VisionAddIn_Ocr** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **液晶表示・製品銘板・ロット印字 OCR 専用アドオン（`VisionAnalysis.Ocr.dll`）** です。

ユーザー環境へ導入された **`Tesseract.dll`** への動的連携（`ExternalVisionSdkResolver`）およびオフライン検証用 **`.ocr.txt` サイドカーフォールバック** に対応することで、クラウド API を一切不要としながら、完全オフライン環境で日本語・英語の液晶文字、製品銘板の型式・製造年月、ロット番号印字を高速に読み取り、標準 `.xlsx` ワークシートの結果セルへ自動転記します。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_Ocr.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳細マニュアルは **[Ocr 取扱説明書](./Manual/Ocr/Ocr取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## ✨ 主な機能・特徴

1. **`Tesseract.dll` 動的連携 ＋ `.ocr.txt` サイドカーフォールバック（完全オフライン）**
   * 別途配置した正規 `Tesseract.dll` へ動的連携して日本語（`jpn` / `ja`）・英語（`eng` / `en`）の文字認識を完全オフラインで実行でき、SDK 未配置時の検証環境でも `.ocr.txt` サイドカーファイルによるフォールバック認識に対応します。
2. **正規表現による必要文字列のピンポイント抽出**
   * `P3` に抽出正規表現を指定することで、銘板や画面内の余分な文字を除外し、型番・ファームウェア版数・ロット番号・エラーコードだけを正確に取り出せます。
3. **ROI 限定認識 ＆ エビデンス画像保存連携**
   * 対象テキスト領域だけを ROI で切り出して認識精度を高め、読取結果を重ねたエビデンス画像を Excel 成績書へ自動貼付できます。

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_Ocr`**（別名：`Vis_ReadOCR`） | `P1`: ROI 名<br>`P2`: 言語（`ja` / `en`）<br>`P3`: 抽出正規表現（任意） | `OK: <text>` / `OK: (Empty)` | 液晶画面・製品銘板・ラベル・ロット印字の文字認識と照合 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **使用エンジン** | `Tesseract.dll`（動的連携）＋ `.ocr.txt` サイドカーフォールバック（外部 API 不要） |
| **対応ライセンス** | `VisionAddIn_Ocr.License`（未配置時は 10 分間試用モード対応） |

---

## 🔗 VisionAddIn 機能別アドオン・ラインナップ

| フェーズ | アドオン名 | 提供コマンド | ページ |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **`VisionAddIn_Barcode`** | `Vis_ReadBarcode`（QR / 1D・2D 読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Barcode) |
| **Phase 1** | **`VisionAddIn_Color`** | `Vis_CheckColor`（LED 点灯色・点滅判定） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Color) |
| **Phase 1** | **`VisionAddIn_Inspect`** | `Vis_CheckPresence` / `Vis_DiffCheck`（部品有無・差分） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Inspect) |
| **Phase 2** | **`VisionAddIn_7Seg`** | `Vis_Read7Seg`（7 セグ数値読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_7Seg) |
| **Phase 2** | **`VisionAddIn_Ocr`** *(本ページ)* | `Vis_Ocr`（液晶・銘板 OCR） | 本ページ |
| **Phase 2** | **`VisionAddIn_Measure`** | `Vis_MeasureDim`（寸法・角度計測） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Measure) |
| **Phase 3** | **`VisionAddIn_AI`** | `Vis_OnnxInfer`（ONNX 外観 AI 推論） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_AI) |

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
