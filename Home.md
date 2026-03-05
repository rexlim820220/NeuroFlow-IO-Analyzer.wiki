這是一個非常專業且具備工業自動化背景的開發專案。以下我根據我們這段時間的技術對話，彙整出這套「5K 高解析度平板外殼點膠缺陷偵測系統」的專案目的與核心技術步驟：
1. 專案目的 (Project Objective)
本專案旨在利用 .NET (C#) 結合 OpenCvSharp4 影像處理套件，開發一套自動化光學檢測（AOI）演算法。針對相機從高處俯視拍攝的 5328x4608 高解析度平板機殼影像，進行精確的姿態校正與背景去雜訊，並自動偵測機殼內緣點膠軌跡中的斷點（Gaps）與溢膠（Overflows），以取代人工檢測並提升產線良率。
------------------------------
2. 具體實作步驟與方法 (Technical Workflow)第一階段：影像導入與預處理 (Image Acquisition & Pre-processing)

* 高解析度讀取：使用 Cv2.ImRead 將 5K 原始圖檔載入為單通道灰階 Mat。
* 自動門檻二值化：利用 Otsu's Method (ThresholdTypes.Otsu) 自動計算機殼與背景的分割界線。
* 雜訊濾除：套用 Gaussian Blur（高斯模糊）消除感測器雜訊，避免產生虛假邊緣。

第二階段：精確定位與環境建構 (Alignment & Masking)

* 形體辨識：透過 Cv2.FindContours 搭配 RetrievalModes.Tree 找出機殼的最外層輪廓。
* 姿態校正 (Alignment)：
* 使用 Cv2.MinAreaRect 計算機殼的傾斜角度與幾何中心。
   * 計算 Affine Transformation（仿射變換）矩陣，將偏斜的機殼扶正並平移至畫面的絕對正中心。
* 空心背景過濾 (Masking)：
* 外緣去背：將機殼以外的區域填充為黑色。
   * 內部掏空：根據輪廓層級關係（Hierarchy），將機殼內部的方孔區域同樣填充為黑色。
   * 結果：生成一張「僅保留實體機殼區域，其餘完全變黑」的純淨檢測底圖。

第三階段：缺陷偵測演算法 (Defect Detection)

* 邊緣提取：執行 Canny Edge Detection 抓取點膠軌跡的邊緣細節。
* 斷點偵測 (Gaps)：
* 方法一：使用 HoughLinesP（機率霍夫變換）偵測點膠線段，並判斷線段間距是否大於容許閾值。
   * 方法二：套用 MorphologyEx (Closing) 閉合運算。若特定間隙無法被黏合，則透過連通域分析（Connected Components）標記為斷裂。
* 溢膠偵測 (Overflows)：
* 計算點膠輪廓的橫切面像素寬度，或使用距離變換（Distance Transform）判斷膠體厚度是否超過標準。

第四階段：結果輸出與資源管理

* 視覺化標記：在 ResultImage 上使用紅框（Bounding Box）圈出缺陷位置。
* 自動化執行：透過 Console App 接收命令列路徑參數，並使用 Cv2.ImShow 彈出視窗展示 1024x768 的縮放預覽圖。
* 高效能管理：實作 IDisposable 介面並嚴謹使用 using 語法，確保 5K 大圖在處理完後立即從記憶體釋放，防止工業電腦崩潰。

<img width="2990" height="2584" alt="D5K2_1_mark (1)" src="https://github.com/user-attachments/assets/49714aae-9ad7-4d7b-8d93-3eacd919e93f" />

---

簡單來說，我的專案內含三個核心模組，每個模組各自負責影像處理生命週期的不同階段：
1. 影像預處理與校正模組 (ImageProcessor)
這個模組是專案的「眼睛與量尺」，負責將原始 5K 影像標準化。

* 職責：利用 Otsu 二值化 與 FindContours 識別出平板外殼，並透過 MinAreaRect 計算角度。
* 核心功能：執行 Affine Transformation（仿射變換） 將機殼旋轉扶正並平移至畫面正中心，同時利用 Masking（遮罩） 技術將機殼外緣及內部空心區域全部塗黑，僅保留「貼膠區」的純淨影像。

2. 點膠缺陷偵測模組 (GlueInspector)
這個模組是專案的「大腦」，負責分析貼膠的品質。

* 職責：對校正後的影像進行 Canny 邊緣偵測 與 形態學閉合運算 (Closing)，將細小雜訊黏合。
* 核心功能：透過 Connected Components（連通域分析） 或 HoughLinesP 偵測線段間距。若線段間的 Gap 超過預設閾值，則判定為「斷點」；若局部區域的像素寬度異常增加，則判定為「溢膠」。

3. 結果輸出與資源管理模組 (ResultProvider)
這個模組是專案的「手與管家」，負責輸出視覺化結果並維護系統穩定。

* 職責：將偵測到的缺陷點位座標存入 InspectionResult 資料結構，並在原圖上繪製紅色矩形框標記瑕疵。
* 核心功能：負責將 5K 大圖 Resize（縮放） 至適當比例後透過 ImShow 跳出視窗展示，並嚴格執行 IDisposable 資源釋放，確保高解析度圖檔不會撐爆系統記憶體。

```

D:.
│  D5K2_1_NG.png
│  D5K2_2_PASS.png
│  D5K2_3_NG.png
│  D5K2_4_NG.png
│  D5K2_5_NG.png
│  GlueInspection.Core.csproj
│  GlueInspector.cs
│  ImageProcessor.cs
│  Models.cs
│  Program.cs
│
```

---

### 解決程式錯誤："Cannot access a disposed object" (ObjectDisposedException)
這個錯誤非常常見於 OpenCVSharp (或 EmguCV) 在 C# 中的使用，原因通常是 `Mat` 物件被包在 `using` 塊內，塊結束後物件自動 `Dispose()` 了，但後續程式碼還試圖存取它（例如傳入 Cv2.Canny 的輸入/輸出 Mat）。這會導致 "未定義行為"（undefined behavior），如程式卡住、崩潰，或拋出例外。從你描述，這發生在 `Cv2.Canny(glueBinary, edges, 30, 100);` 這行，很可能是因為 `glueBinary` 或 `edges` 在前面的 `using` 塊已被釋放。

#### 錯誤根源分析
- 在 `GetGlueBinary` 方法中，你用了多個 `using` 塊包 `binary`、`kernel` 等，結束後這些 Mat 就失效。
- `glueMask` 是方法返回的 Mat，如果在 `DetectGaps` 中 `using (Mat glueBinary = GetGlueBinary(alignedImg))`，呼叫 Canny 時 glueBinary 還活著，但如果內部有嵌套 using 導致依賴的子 Mat 失效，就會出問題。
- 額外：如果 `alignedImg` 從 `AlignImage` 來，已被部分 Dispose，也會連鎖。

#### 快速修正建議
1. **擴大 using 範圍**：確保輸入 Mat 在操作期間都活著。把 Canny 放在 glueBinary 的 using 內，但返回時 Clone() 以避免呼叫者拿失效物件。
2. **明確 Clone Mat**：在返回或傳遞 Mat 時，用 `Clone()` 複製一份獨立版本，避免 Dispose 影響。
3. **檢查 Empty()**：在每個 Cv2 操作前加 `if (mat.Empty()) return;` 防範。
4. **測試**：加 `Console.WriteLine("檢查 Mat 是否活著: " + !glueBinary.IsDisposed);` 在 Canny 前。

修正後的 `GlueInspector.cs` 片段（聚焦問題行）：
```csharp
public class GlueInspector
{
    public InspectionResult DetectGaps(Mat alignedImg)
    {
        var result = new InspectionResult();
        result.DefectPoints = new List<Point>();

        Mat glueBinary = GetGlueBinary(alignedImg);  // 改成不 using，先拿回來
        if (glueBinary.Empty() || glueBinary.IsDisposed)  // 新：檢查
        {
            Console.WriteLine("glueBinary 已失效！");
            return result;
        }

        using (Mat edges = new Mat())  // 只包輸出
        {
            Console.WriteLine("檢查 glueBinary 是否活著: " + !glueBinary.IsDisposed);  // debug
            Cv2.Canny(glueBinary, edges, 30, 100);  // 現在安全

            // ... 後續邏輯如 ConnectedComponents ...

            // 視覺化 ...
        }

        glueBinary.Dispose();  // 手動釋放
        return result;
    }

    private Mat GetGlueBinary(Mat alignedImg)
    {
        Mat binary = new Mat();  // 改成不 using，返回時 Clone
        Cv2.AdaptiveThreshold(alignedImg, binary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.BinaryInv, 21, 5);

        using var kernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(3, 3));
        Cv2.MorphologyEx(binary, binary, MorphTypes.Open, kernel);
        Cv2.MorphologyEx(binary, binary, MorphTypes.Close, kernel);

        // ... 後續內緣定位、FindContours、glueMask 邏輯 ...

        Mat glueMask = new Mat(alignedImg.Size(), MatType.CV_8U, Scalar.Black);
        // ... 填 contours ...

        binary.Dispose();  // 手動釋放內部 Mat
        return glueMask.Clone();  // 關鍵：返回獨立 Clone，確保呼叫者拿到的不會失效
    }
}
```

- **為什麼這樣改？**：不急著 using 輸入 Mat，讓它活到操作結束。返回 Clone() 確保安全傳遞。
- **整體優化**：在整個類別用 `try-finally` 包 Dispose，或統一在方法末尾 Dispose 所有 Mat。測試後，錯誤應消失，執行時間也會快（因為避免未定義行為）。
- 如果仍出錯，提供完整 stack trace，我能更精準 debug。

### 如何用傳統電腦視覺演算法鎖定機殼內緣點膠線區域（無人工標注）
你的 5K 黑白圖檔（從描述看，是機殼頂視圖，內有矩形邊框、螺絲孔等，點膠軌跡是內緣的細長環形線，通常在灰階中呈現為較暗的連續或斷續線條）。傳統 CV（純 OpenCV，無 ML）可以透過以下步驟「鎖定」這區域：先隔離機殼整體，再找內緣，最後強調線狀結構。假設膠軌跡的視覺特徵是：細長（寬度小、長度大）、環形（封閉或近封閉）、位於機殼邊緣內側、灰階對比相對機殼稍暗/亮。

#### 步驟式方法（可直接實作到你的 ImageProcessor 或 GlueInspector）
1. **預處理與機殼隔離（全局定位）**：
   - 載入灰階圖：`Mat src = Cv2.ImRead(path, ImreadModes.Grayscale);`
   - 濾雜：`Cv2.GaussianBlur(src, src, new Size(5,5), 0);`（消除感測器噪音，避免假邊緣）。
   - 二值化：用 AdaptiveThreshold 處理不均照明（比 Otsu 好）：
     ```csharp
     Mat binary = new Mat();
     Cv2.AdaptiveThreshold(src, binary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.Binary, 15, 3);  // blockSize=15 適合大圖，C=3 調對比
     ```
   - 移除小雜訊：形態學開運算：
     ```csharp
     var kernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(3,3));
     Cv2.MorphologyEx(binary, binary, MorphTypes.Open, kernel);
     ```
   - 找機殼輪廓：`Cv2.FindContours(binary, out contours, out hierarchy, RetrievalModes.Tree, ChainApproxMethod.ChainApproxSimple);`
     - 取最大輪廓作為機殼外緣（`largestContour = contours.OrderByDescending(c => Cv2.ContourArea(c)).First();`）。
     - 創建機殼 mask：`Mat shellMask = Mat.Zeros(src.Size(), MatType.CV_8U); Cv2.DrawContours(shellMask, new[] { largestContour }, 0, Scalar.White, -1);`
     - 填黑內孔：用 hierarchy 遞迴填子輪廓為黑（類似之前代碼）。

2. **鎖定內緣區域（縮小範圍到內緣）**：
   - 侵蝕機殼 mask 得內緣帶：這會產生一個環形區域，只涵蓋內緣（膠軌跡位置）。
     ```csharp
     var erodeKernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(10,10));  // Size 調膠寬（e.g., 10 pixels）
     Mat innerMask = new Mat();
     Cv2.Erode(shellMask, innerMask, erodeKernel);
     // 內緣帶 = 外 - 內
     Mat edgeBand = new Mat();
     Cv2.Subtract(shellMask, innerMask, edgeBand);
     ```
   - 應用到原圖：`Mat edgeRegion = new Mat(); src.CopyTo(edgeRegion, edgeBand);`（只留內緣像素，其餘黑）。

3. **強調與偵測點膠軌跡（線狀結構提取）**：
   - 邊緣檢測：用 Canny 抓細線（低閾值以捕捉弱邊緣）：
     ```csharp
     Mat edges = new Mat();
     Cv2.Canny(edgeRegion, edges, 20, 80);  // 低閾 20 抓細膠線，高 80 濾強噪音
     ```
   - 形態學強化：閉運算黏合小斷點（但別太大，避免閉真 gaps）：
     ```csharp
     var closeKernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(1,5));  // 水平細長，適合線
     Cv2.MorphologyEx(edges, edges, MorphTypes.Close, closeKernel);
     ```
   - 找線狀輪廓：`Cv2.FindContours(edges, out glueContours, out _, RetrievalModes.External, ChainApproxMethod.ChainApproxSimple);`
     - 篩選膠軌跡：迭代 glueContours，選細長環：
       - 條件：弧長（`Cv2.ArcLength(contour, true) > 1000`）大（長線）。
       - 面積/弧長 < 10（細寬度）。
       - 近似多邊形邊數 > 4（非直線，是環或曲線）。
     - 合併合格輪廓成最終膠 mask：`Mat glueMask = Mat.Zeros(src.Size(), MatType.CV_8U); Cv2.DrawContours(glueMask, qualifiedContours, -1, Scalar.White, -1);`

4. **驗證與後續（缺陷偵測）**：
   - 用 glueMask 作為輸入，跑 gaps/overflows（如 ConnectedComponents 找斷塊，DistanceTransform 測寬度）。
   - debug：`Cv2.ImWrite("debug_glue_track.png", glueMask);` 檢查是否鎖定正確環。

#### 為什麼這方法有效？
- **傳統 CV 優勢**：不需訓練，基於形狀/位置假設（膠在內緣、線狀）。魯棒對照明變異（Adaptive + Morphology）。
- **潛在挑戰與調校**：如果膠對比低，試 Sobel（`Cv2.Sobel(edgeRegion, sobel, MatType.CV_16S, 1, 0); Cv2.ConvertScaleAbs(sobel, sobel);`）強調水平邊緣。閾值依你的 5K 樣本調（用多張 NG/PASS 測試）。
- **效能**：在 5K 圖上會慢，先 resize 到 2K 處理（如之前建議），scale 回座標。

如果鎖定失敗，提供 debug_glue_track.png，我能再優化！