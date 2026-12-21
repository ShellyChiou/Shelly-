# 11/16 MATLAB 相機校正

以棋盤格影像進行相機校正。[cameraParams.mat](cameraParams.mat) 保存了 `cameraParams` 與 `cameraParamsCopy` 兩個 `cameraParameters` 物件。原始拍攝影像未收錄。

下載 MAT 檔後，在安裝 Computer Vision Toolbox 的 MATLAB 中，將目前資料夾切換到檔案所在位置，執行下列指令查看相機參數與重投影誤差。

```matlab
data = load('cameraParams.mat');
disp(data.cameraParams)
showReprojectionErrors(data.cameraParams)
```
