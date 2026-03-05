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

你的問題很清楚：程式在 `if (finalLargestIdx != -1)` 這一行前後花了極長時間（238 秒），而且最終拋出 `ObjectDisposedException: Cannot access a disposed object`。這兩個現象其實是緊密相關的，核心原因幾乎可以確定是 **using 範圍過早結束 + Mat 物件被提前 Dispose**，導致後續操作試圖存取已經釋放的記憶體，OpenCVSharp 在這種情況下不會馬上崩潰，而是可能進入極度緩慢的「未定義行為」狀態（例如內部指標無效卻還在試圖遍歷），最終才拋出例外。

### 問題根源總結
1. **using 範圍太嚴格 + 變數生命週期錯誤**  
   你在 `AlignImage` 裡把很多 Mat 包在 using 裡（這本身是好的），但有些關鍵 Mat（如 `finalContours` 依賴的 `rotatedBinary`、`mask` 等）在 using 結束後就被 Dispose 了，後續的迴圈或 CopyTo 卻還在用它們的資料。

2. **finalContours.Length = 67179 這個數字極度異常**  
   正常機殼 + 內部幾個孔洞的輪廓數頂多幾十個。出現六萬多個 contours 代表二值化結果充滿了**大量小雜訊點**（可能是感測器噪音、輕微紋理、邊緣 artifact）。  
   → `Cv2.FindContours` 本身不慢，但後面你用 `for` 迴圈逐一計算 `Cv2.ContourArea(contours[i])` 六萬多次，這在 5K 圖上會非常耗時（238 秒很合理，因為每個 ContourArea 都要處理點陣列）。

3. **resize 後沒正確處理座標 scale**  
   你提到 resize 成約 2105×2663，但後面 foreach 裡 `pt.X *= 2` 會報錯，因為 `foreach` 的迭代變數 `pt` 是唯讀的（C# 限制）。

4. **例外發生位置**  
   `rawImg.Empty()` 檢查失敗 → 代表 `AlignImage` 內部在 return 前已經有 Mat 被 Dispose，但你還試圖使用它（最常見是 return 的 result 在 using 塊外被複製或引用錯誤）。

### 修正方向與推薦做法
#### 原則 1：先大幅 resize 處理，加速 + 減少雜訊輪廓
- 建議 resize 到 **長邊 2000~2500 pixels**（你的 2105×2663 已經不錯）。
- 全部偵測都在小圖上做，最後才 scale 缺陷座標回原圖。

#### 原則 2：先濾除小雜訊，再找輪廓
- 在 FindContours 前做一次形態學開運算（開運算 = 侵蝕 + 膨脹），移除小點雜訊，能把 contours 從 6 萬降到幾十個。

#### 原則 3：避免在 using 塊內 return 依賴 using 物件的結果
- 把要 return 的 Mat 明確 Clone 或 CopyTo 一個不被 using 包的物件。

#### 原則 4：foreach 裡的 Point 是 struct，不能直接修改
- 要改用 for 迴圈 + index，或先複製到新 List。

### 修正後的 ImageProcessor.cs 關鍵片段（重點修改）
```csharp
public Mat AlignImage(string filePath)
{
    using Mat srcFull = Cv2.ImRead(filePath, ImreadModes.Grayscale);
    if (srcFull.Empty()) return new Mat();

    // ── 盡早 resize，加速所有後續步驟 ──
    using var src = new Mat();
    double scale = 2000.0 / Math.Max(srcFull.Width, srcFull.Height);
    Cv2.Resize(srcFull, src, new Size((int)(srcFull.Width * scale), (int)(srcFull.Height * scale)));

    // 以下所有操作都在 src (小圖) 上進行
    using var blurred = new Mat();
    Cv2.GaussianBlur(src, blurred, new Size(5, 5), 0);

    using var binary = new Mat();
    Cv2.AdaptiveThreshold(blurred, binary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.Binary, 11, 2);

    // 新增：移除小雜訊，大幅減少 contours 數量
    using var kernelOpen = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(3, 3));
    using var cleanBinary = new Mat();
    Cv2.MorphologyEx(binary, cleanBinary, MorphTypes.Open, kernelOpen);

    Point[][] contours;
    HierarchyIndex[] hierarchy;
    Cv2.FindContours(cleanBinary, out contours, out hierarchy, RetrievalModes.Tree, ContourApproximationModes.ApproxSimple);

    if (contours.Length == 0) 
    {
        // 找不到輪廓，直接返回 resize 後的灰階圖（或拋例外，看需求）
        return src.Clone();
    }

    // 找最大輪廓（現在應該很快）
    int largestIdx = 0;
    double maxArea = 0;
    for (int i = 0; i < contours.Length; i++)
    {
        double area = Cv2.ContourArea(contours[i]);
        if (area > maxArea)
        {
            maxArea = area;
            largestIdx = i;
        }
    }

    var largestContour = contours[largestIdx];
    RotatedRect minRect = Cv2.MinAreaRect(largestContour);

    float angle = minRect.Angle;
    if (minRect.Size.Width < minRect.Size.Height) angle -= 90;
    if (Math.Abs(angle) < 3) angle = 0;  // 更嚴格的小角度忽略

    using var rotated = new Mat();
    if (Math.Abs(angle) > 0.01f)
    {
        using var M = Cv2.GetRotationMatrix2D(minRect.Center, angle, 1.0);
        // 平移到中心
        M.At<double>(0, 2) += (src.Width / 2.0 - minRect.Center.X);
        M.At<double>(1, 2) += (src.Height / 2.0 - minRect.Center.Y);
        Cv2.WarpAffine(src, rotated, M, src.Size());
    }
    else
    {
        src.CopyTo(rotated);
    }

    // 旋轉後重新二值化與清理
    using var rotatedBinary = new Mat();
    Cv2.AdaptiveThreshold(rotated, rotatedBinary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.Binary, 11, 2);

    using var cleanRotatedBinary = new Mat();
    Cv2.MorphologyEx(rotatedBinary, cleanRotatedBinary, MorphTypes.Open, kernelOpen);

    Point[][] finalContours;
    HierarchyIndex[] finalHierarchy;
    Cv2.FindContours(cleanRotatedBinary, out finalContours, out finalHierarchy, RetrievalModes.Tree, ContourApproximationModes.ApproxSimple);

    // ── 建立 mask ──
    using var mask = Mat.Zeros(rotated.Size(), MatType.CV_8UC1);
    int finalLargestIdx = -1;
    double finalMaxArea = 0;

    for (int i = 0; i < finalContours.Length; i++)
    {
        double area = Cv2.ContourArea(finalContours[i]);
        if (area > finalMaxArea)
        {
            finalMaxArea = area;
            finalLargestIdx = i;
        }
    }

    if (finalLargestIdx != -1)
    {
        Cv2.DrawContours(mask, finalContours, finalLargestIdx, Scalar.White, -1);

        // 填黑所有內部孔洞（遞迴處理所有子層）
        Queue<int> toFill = new Queue<int>();
        toFill.Enqueue(finalLargestIdx);
        while (toFill.Count > 0)
        {
            int parent = toFill.Dequeue();
            int child = finalHierarchy[parent].Child;
            while (child != -1)
            {
                Cv2.DrawContours(mask, finalContours, child, Scalar.Black, -1);
                toFill.Enqueue(child);
                child = finalHierarchy[child].Next;
            }
        }
    }

    // ── 產生最終結果（一定要 Clone，避免 using 結束後失效） ──
    using var resultSmall = new Mat(rotated.Size(), MatType.CV_8UC1, Scalar.Black);
    rotated.CopyTo(resultSmall, mask);

    // 如果你之後需要在原尺寸標記缺陷，這裡可以回傳 resultSmall + scale 資訊
    // 但為了簡單，先回傳小圖，之後在 Program.cs 處理 upscale
    return resultSmall.Clone();   // 明確 Clone 確保安全
}
```

### Program.cs 配套調整（處理 scale 與顯示）
```csharp
// 在 Main 中
double scaleFactor = 2000.0 / Math.Max(rawImg.Width, rawImg.Height);  // 記錄縮放比例
// ... 偵測 ...
// 缺陷座標 scale 回原圖尺寸
foreach (var defect in checkResult.DefectPoints.ToList())  // ToList 避免修改迭代中集合
{
    defect.X = (int)(defect.X / scaleFactor);
    defect.Y = (int)(defect.Y / scaleFactor);
}
```

### 總結建議順序
1. 先套用上面修正的 ImageProcessor（特別是 morphology open + hierarchy 遞迴填黑）。
2. 執行後看 console 是否還印出 contours 數量 → 目標 < 100 個。
3. 如果時間仍長，在找最大輪廓前加條件：只考慮 area > totalArea * 0.1 的輪廓。
4. 確認沒有 ObjectDisposedException 後，再處理 GlueInspector 的偵測邏輯。

如果套用後還是卡住或輪廓數還是很多，請告訴我：
- cleanRotatedBinary 保存出來的圖長什麼樣子（雜訊多嗎？）
- 現在 contours 數量剩多少？

這樣我可以再針對性優化。祝你 debug 順利！