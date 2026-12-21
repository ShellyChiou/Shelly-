# 10/12 影像資料蒐集、標註與 YOLO 資料集

資料集只有咖啡杯（`coffee_mug`）一個類別，類別編號為 `0`。

| 檔案或資料夾 | 內容 |
| --- | --- |
| [data.yaml](dataset/data.yaml) | 設定類別與影像路徑 |
| [labels/train](dataset/labels/train) | 訓練集的 16 份標註 |
| [labels/val](dataset/labels/val) | 驗證集的 4 份標註 |

原始影像未收錄。使用時將 `dataset` 放在 `/content/`，或修改 `data.yaml` 的 `path`。把與標註同名的 JPG 影像分別放進 `dataset/images/train/` 和 `dataset/images/val/`。
