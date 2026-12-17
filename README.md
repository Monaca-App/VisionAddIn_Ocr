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

> [!TIP]
> **ネット接続ゼロ・クラウド課金ゼロ！工場の「液晶画面・製品銘板・製造日・ロット印字」を Excel へ自動テキスト化！**  
> **VisionAddIn_Ocr** を導入すると、外部クラウド API を一切使わない **完全オフライン環境** で、日本語・英語の印字や液晶メッセージをカメラから読み取り、Excel セルへ自動記録できます。  
> **正規表現ピンポイント抽出（`P3`）** を標準装備しているため、余分な文字を自動で弾き、「ロット番号だけ」「型番だけ」をきれいに抜き出して即座に照合・集計できます。

**VisionAddIn_Ocr** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **液晶表示・製品銘板・ロット印字 OCR 専用アドオン（`VisionAnalysis.Ocr.dll`）** です。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_Ocr.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳しい手順・認識率を上げるコツ・正規表現レシピは **[Ocr 取扱説明書](./Manual/Ocr/Ocr取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## 🌟 導入メリット（Before / After）

| 比較項目 | 導入前（目視チェック・手入力） | 導入後（VisionAddIn_Ocr 導入） |
| :--- | :--- | :--- |
| **印字ミスの見落とし** | 似た英数字（`0/O`, `1/I`）や製造日の誤印字を目視で見落とす | 自動文字認識＋正規表現・Excel 照合で誤印字・印字抜けを即検出 |
| **セキュリティ・運用費** | クラウド OCR はネット接続・従量課金・社外送信審査が必要 | 完全オフライン実行のため追加課金ゼロ・閉域工場 PC で即稼働 |
| **データ加工の手間** | 銘板全体を読むと不要な文字や記号が混ざって整理が大変 | `P3` の正規表現で `LOT-261204` のように必要な項目だけ自動抽出 |

---

## 🏭 こんな現場・業務におすすめ（活用シーン）

| 現場・業務 | 言語（`P2`） | 抽出正規表現（`P3`）の例 |
| :--- | :--- | :--- |
| **製品パッケージ・基板のロット印字検査** | `en` | `LOT-[0-9]{6}` |
| **製造年月日・消費期限の印字チェック** | `en` | `20[0-9]{2}[./-][0-9]{2}[./-][0-9]{2}` |
| **製品銘板の型番・シリアル自動転記** | `en` | `[A-Z]{2,4}-[0-9]{4,6}` |
| **計測器・操作パネルの日本語エラー表示監視** | `ja` | `(正常|運転中|異常|エラー)` |

---

## ✨ 主な機能・特徴

1. **`Tesseract.dll` 動的連携 ＋ `.ocr.txt` サイドカーフォールバック（完全オフライン）**
   * 別途配置した正規 `Tesseract.dll` へ動的連携して日本語（`ja`）・英語（`en`）の文字認識を完全オフラインで実行でき、SDK 未配置時の検証環境でも `.ocr.txt` サイドカーファイルによるフォールバック認識に対応します。
2. **正規表現による必要文字列のピンポイント抽出**
   * `P3` に抽出正規表現を指定することで、銘板や画面内の余分な文字を除外し、型番・ファームウェア版数・ロット番号・エラーコードだけを正確に取り出せます。
3. **ROI 限定認識 ＆ エビデンス画像保存連携**
   * 対象テキスト領域だけを ROI で切り出して認識精度を高め、読取結果を重ねたエビデンス画像を `Cam_PasteToCell` で Excel 成績書へ自動貼付できます。

---

## 🚀 最短 3 ステップ導入イメージ ＆ マクロ記述例

1. **印字面が水平・鮮明に映るようにカメラを設置する（AE / AF ロック）**
2. **読みたい文字行だけを囲む ROI を登録する**
3. **Excel シートから `Vis_Ocr` を実行するだけ！**

```csv
,SEQUENCE, 010, Cam_Open, "FILE:.\TestImages"
,SEQUENCE, 020, Cam_SetROI, "ROI_LABEL", "0.15,0.40,0.70,0.20"
,SEQUENCE, 030, Cam_Capture
,SEQUENCE, 040, Vis_Ocr, "ROI_LABEL", "en", "LOT-[0-9]{6}"
,SEQUENCE, 050, Cam_PasteToCell, "B10", "320,240"
,SEQUENCE, 060, Cam_Close
```

* **抽出成功時のセル出力例**: `OK: LOT-261204`
* **未検出・不一致時のセル出力例**: `OK: (Empty)`

---

## 🔌 提供コマンド仕様

| コマンド名（別名） | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_Ocr`**<br>（別名：`Vis_ReadOCR`） | `P1`: ROI 名<br>`P2`: 言語（`en` / `ja`、省略時 `en`）<br>`P3`: 抽出正規表現（任意） | `OK: <text>` ／ `OK: (Empty)` | 液晶画面・製品銘板・ラベル・ロット印字の文字認識と照合 |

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

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/VisionAddIn_Ocr/raw/main/Setup/VisionAddIn_Ocr_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionAddIn_Ocr_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Ocr/raw/main/Setup/VisionAddIn_Ocr_Setup.zip)）が直接ダウンロードされます。展開後、`VisionAnalysis.Ocr\setup.exe`（または `VisionAnalysis.Ocr.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn)** （`Vision.Setup` および `VisionAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/VisionAddIn_Ocr_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Ocr/raw/main/Setup/VisionAddIn_Ocr_Setup.zip)（収録内容: `VisionAnalysis.Ocr/setup.exe`, `VisionAnalysis.Ocr/VisionAnalysis.Ocr.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Vision** をすべて終了します。
2. ダウンロードした **`VisionAddIn_Ocr_Setup.zip`** を展開し、 **`VisionAnalysis.Ocr/`** フォルダ内の **`setup.exe`** （または **`VisionAnalysis.Ocr.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` へ、サンプル資材は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\VisionAddIn\Read\Ocr\` へ配置されます。
3. インストール完了後、Excel（または `Vision.exe`）を起動し、`Vis_Ocr` コマンドが利用可能であることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisionAnalysis.Ocr`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（VisionAddIn_Ocr）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`VisionAddIn`）・`Vision.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥98,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ocr) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥8,800** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ocr) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥3,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ocr) |

* ※ **ライセンスファイル名**: `VisionAddIn_Ocr.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\VisionAddIn_Ocr.License`（または `%USERPROFILE%\Desktop\Monaca\VisionAddIn_Ocr.License`、`VisionEmulator` と共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [VisionAddIn 本体 README](https://github.com/Monaca-App/VisionAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **詳細マニュアル**: [Ocr 取扱説明書](./Manual/Ocr/Ocr取扱説明書.Md)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
