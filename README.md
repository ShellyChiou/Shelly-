<div align="center">

# 智慧辨識檢測與應用 · 課程作品集

**逢甲大學 115 學年度第 1 學期｜電機三甲｜邱云伶**

作業報告、課堂練習與期末專題（跌倒偵測識別）

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](#)
[![PyTorch](https://img.shields.io/badge/PyTorch-CNN-EE4C2C?logo=pytorch&logoColor=white)](#)
[![Google Colab](https://img.shields.io/badge/Colab-T4%20GPU-F9AB00?logo=googlecolab&logoColor=white)](#)
[![YOLO](https://img.shields.io/badge/Ultralytics-YOLO-111F68)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-Web%20App-F7DF1E?logo=javascript&logoColor=black)](final-project/web)
[![Live Demo](https://img.shields.io/badge/Demo-pose--detector--six.vercel.app-000000?logo=vercel&logoColor=white)](https://pose-detector-six.vercel.app)

<img src="docs/images/fall-detection-og.png" width="720" alt="跌倒偵測系統畫面">

</div>

## 目錄

| 類別 | 內容 | 重點成果 | 連結 |
| --- | --- | --- | --- |
| 作業 1 | CNN 參數調整（Fashion-MNIST） | 測試準確度 94.38% | [實驗報告](homework/hw1-cnn-fashion-mnist/report.pdf) |
| 作業 2 | 工地安全檢查 CNN（安全帽辨識＋電子圍籬） | 測試準確度 95.26% | [實作報告](homework/hw2-construction-safety-cnn/report.pdf) |
| 作業 | MATLAB 證書 | 「MATLAB 入門之旅」完成度 100%（2 小時） | [證書照片](homework/matlab-certificate/matlab-onramp.png) |
| 練習 1012 | YOLO 咖啡杯資料集 | 20 份標註檔，訓練集 16 份、驗證集 4 份 | [設定與標註](practice/1012-image-dataset-yolo) |
| 練習 1116 | MATLAB 相機校正 | 儲存棋盤格相機校正參數 | [校正結果](practice/1116-camera-calibration) |
| 課堂練習 | MATLAB 與 3D 視覺 | 相機投影、人臉特徵點與月球地形重建 | [成果摘要](practice/README.md#matlab-與-3d-視覺) |
| 期末專題 | 跌倒偵測識別（瀏覽器端姿勢估計） | 9 種模型 × 2,017 部影片評估，F1 最高 77.76% | [final-project](final-project) |

## 期末專題：跌倒偵測識別

用一般鏡頭在瀏覽器裡即時偵測每個人的 17 個關節，用 5 條關鍵點規則判斷跌倒，再用兩段式警報減少誤報。影像都在使用者的裝置上運算，不會上傳。

- **線上成果網頁：** https://pose-detector-six.vercel.app
- **網頁程式：** [final-project/web](final-project/web)
- **報告與簡報：** [final-project/docs](final-project/docs)

| 9 種模型的混淆矩陣 | F1-score 比較 |
| --- | --- |
| <img src="docs/images/fp-confusion-9models.png" width="420"> | <img src="docs/images/fp-f1.png" width="420"> |

## 作業成果一覽

### [作業 1 · Fashion-MNIST 服飾分類](homework/hw1-cnn-fashion-mnist)

模型改用三個卷積區塊，加入批次正規化，並以 AdamW 訓練 12 個週期。報告的指標摘要列出測試準確度 94.38%、宏平均精確率 94.35% 與宏平均召回率 94.38%。

| 模型與訓練設定 | 測試結果 |
| --- | --- |
| <img src="docs/images/hw1-changes.png" width="420" alt="原始版與加強版的八項設定比較"> | <img src="docs/images/hw1-results.png" width="341" alt="準確度 94.38%、宏平均精確率 94.35%、宏平均召回率 94.38%"> |

### [作業 2 · 工地安全檢查](homework/hw2-construction-safety-cnn)

模型正確辨識 40 張未戴安全帽影像中的 34 張，召回率為 85.0%。戴安全帽的影像共 192 張，正確辨識 187 張，召回率為 97.4%。

![安全帽分類的測試準確度、混淆矩陣與各類召回率](docs/images/hw2-results.png)

### [MATLAB 證書](homework/matlab-certificate)

![Chiou Yun Ling 的 MATLAB 入門之旅結業證書，2026 年 11 月 16 日完成 100% 課程](homework/matlab-certificate/matlab-onramp.png)

## 資料夾結構

```
Shelly-/
├── homework/                 作業
│   ├── hw1-cnn-fashion-mnist/        CNN 參數調整（Fashion-MNIST）
│   ├── hw2-construction-safety-cnn/  工地安全檢查 CNN
│   └── matlab-certificate/           MATLAB 證書
├── practice/                 課堂練習
│   ├── 1012-image-dataset-yolo/      影像蒐集、標註與資料集
│   └── 1116-camera-calibration/      MATLAB 相機校正
├── final-project/            期末專題：跌倒偵測識別
│   ├── web/                          成果網頁程式（純前端）
│   └── docs/                         報告、簡報、海報
└── docs/images/              README 用的圖片
```

## 怎麼執行

- **YOLO 資料集**需要另外準備與標註同名的影像，詳見[資料夾配置](practice/1012-image-dataset-yolo)。
- **MATLAB 相機校正**可下載 [cameraParams.mat](practice/1116-camera-calibration/cameraParams.mat)，在安裝 Computer Vision Toolbox 的 MATLAB 中載入。
- **成果網頁：** 直接開 [線上網址](https://pose-detector-six.vercel.app)，或在 `final-project/web` 執行 `npx serve .` 本機開啟（模型檔需另外下載，見該資料夾說明）。

## 授權與資料來源

- `final-project/web/` 以 [AGPL-3.0](final-project/web/LICENSE) 授權（內含 AGPL-3.0 的 YOLOv8 模型）。
- 其餘作業與練習程式為課程作業，僅供學習參考。
- 資料集：[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist)（MIT）、[Ultralytics Construction-PPE](https://docs.ultralytics.com/datasets/detect/construction-ppe/)（AGPL-3.0）、Ivan Ursul (2025) [Video-Based Fall Detection Dataset](https://doi.org/10.6084/m9.figshare.28596332.v2)（CC BY 4.0）。資料集影像不放在本 repo。
