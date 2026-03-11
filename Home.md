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

你的兩個問題都很明確：

1. **Step 5.5 的 shellMask 外框外仍有雜訊**（藍色區域外沒完全黑掉），導致內緣帶（紅色）混雜。
2. **執行時間極長（355 秒）** + 返回時拋出 `size() == mask.size()` 的 OpenCVException。

我一步一步解釋原因並給出修正方案。

### 問題 1：外框外仍有雜訊（藍色區域外沒黑掉）
從你描述的 Step 5.5 圖來看：

- 你只畫了 `largestContour`（外框），並填黑內部孔洞，這讓機殼內部變黑（很好）。
- **但是外框外的背景區域仍然是白色**（因為 mask 初始是全黑，畫輪廓時只填了機殼內部，沒把外部背景明確設黑）。
- 當你做 `Cv2.Erode(shellMask, innerMask)` 時，因為外部是白，侵蝕後外部邊緣也會產生殘留白邊，Subtract 時就會混進去。

**正確做法**：在建立 shellMask 時，必須**只保留機殼實體區域**（外白、內黑、外背景黑）。

修正方式（替換你原本的 shellMask 建立部分）：

```csharp
// 建立 shellMask：只保留機殼實體區域（外白、內黑、外部全黑）
using Mat shellMask = Mat.Zeros(resized.Size(), MatType.CV_8U);

// 先畫最外層輪廓（填充白色）
Cv2.DrawContours(shellMask, contours, largestIdx, Scalar.White, -1);

// 遞迴填黑所有內部孔洞
void FillHoles(int parentIdx)
{
    int child = hierarchy[parentIdx].Child;
    while (child != -1)
    {
        Cv2.DrawContours(shellMask, contours, child, Scalar.Black, -1);
        FillHoles(child);
        child = hierarchy[child].Next;
    }
}
FillHoles(largestIdx);

// 關鍵：外部背景已黑（因為 Mat.Zeros），內部孔已黑，外框已白 → 這就是我們要的
Visualizer.Show(shellMask, "Step 5.5: 機殼 mask（外白內黑，外部黑）");
```

這一步已經足夠，**不需要額外 Subtract 外部**，因為 Mat.Zeros 保證外部是黑的。

### 問題 2：執行時間 355 秒 + OpenCVException: size() == mask.size()
這兩個問題的根源幾乎一樣：

- **時間極長**：你的程式碼在 `Cv2.FindContours` 後，迴圈計算 `Cv2.ContourArea(contours[i])` 時，如果 contours 數量非常多（例如數萬個小雜訊輪廓），每個 `ContourArea` 都要遍歷點陣列，5K 級別圖像會極慢。
- **例外原因**：`src.CopyTo(edgeRegion, edgeBand)` 這行報 `size() == mask.size()`，代表 `edgeBand` 的尺寸跟 `src` 不一樣。
  - 因為你 resize 了圖像，但 shellMask / innerMask / edgeBand 都用 `resized.Size()` 建立，卻在 CopyTo 時用了 `src`（原始 5K 大小）。
  - 這是致命錯誤：src 是原始大小，edgeBand 是縮放後大小，尺寸不符 → OpenCV 直接拋例外。

**修正重點**：
- 全部處理都在 `resized` 上進行（小圖），最後如果要回傳原始尺寸，再 resize 回來。
- 嚴格統一所有 Mat 的尺寸為 `resized.Size()`。
- 加速：先形態學開運算濾雜訊，大幅減少 contours 數量。

### 修正後的完整 ImageProcessor.cs（重點段落）

```csharp
public Mat AlignImage(string filePath)
{
    using Mat srcFull = Cv2.ImRead(filePath, ImreadModes.Grayscale);
    if (srcFull.Empty()) return new Mat();

    // ── 縮放到合理大小（加速 + 減少輪廓數） ──
    double maxSide = 2000.0;
    double scale = maxSide / Math.Max(srcFull.Width, srcFull.Height);
    using Mat resized = new Mat();
    Cv2.Resize(srcFull, resized, new Size((int)(srcFull.Width * scale), (int)(srcFull.Height * scale)));

    Console.WriteLine($"縮放至 {resized.Width} x {resized.Height} (scale={scale:F3})");

    using var blurred = new Mat();
    Cv2.GaussianBlur(resized, blurred, new Size(5, 5), 0);

    using var binary = new Mat();
    Cv2.AdaptiveThreshold(blurred, binary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.Binary, 15, 3);

    // 關鍵：先強力開運算濾除極小雜訊，減少 contours 數量
    using var openKernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(5, 5));  // 加大到 5x5
    using var cleanBinary = new Mat();
    Cv2.MorphologyEx(binary, cleanBinary, MorphTypes.Open, openKernel, iterations: 2);

    // FindContours 用 cleanBinary（雜訊少很多）
    Point[][] contours;
    HierarchyIndex[] hierarchy;
    Cv2.FindContours(cleanBinary, out contours, out hierarchy, RetrievalModes.Tree, ContourApproximationModes.ApproxSimple);

    if (contours.Length == 0) return resized.Clone();

    // 找最大輪廓（應該很快）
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

    // 建立 shellMask：只保留機殼實體
    using Mat shellMask = Mat.Zeros(resized.Size(), MatType.CV_8U);

    // 畫外輪廓（白）
    Cv2.DrawContours(shellMask, contours, largestIdx, Scalar.White, -1);

    // 遞迴填黑內部所有孔洞
    void FillHoles(int parentIdx)
    {
        int child = hierarchy[parentIdx].Child;
        while (child != -1)
        {
            Cv2.DrawContours(shellMask, contours, child, Scalar.Black, -1);
            FillHoles(child);
            child = hierarchy[child].Next;
        }
    }
    FillHoles(largestIdx);

    Visualizer.Show(shellMask, "Step 5.5: 機殼 mask（外白內黑，外部黑）");

    // 現在做侵蝕，得到內部實心區域
    using var erodeKernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(20, 20));  // 加大到 20x20，讓內緣帶更窄
    using Mat innerSolid = new Mat();
    Cv2.Erode(shellMask, innerSolid, erodeKernel);

    // 內緣帶 = 外殼 - 內部實心
    using Mat edgeBand = new Mat();
    Cv2.Subtract(shellMask, innerSolid, edgeBand);

    Visualizer.Show(edgeBand, "Step 8: 內緣環帶（藍色區域）");

    // 只保留內緣帶的灰階圖
    using Mat edgeRegion = new Mat();
    resized.CopyTo(edgeRegion, edgeBand);  // 尺寸一致，不會報錯

    Visualizer.Show(edgeRegion, "Step 8.5: 只保留內緣帶的灰階圖");

    // 後續 Canny / Close / 找膠軌跡...
    // （可繼續你的原邏輯，但記得用 edgeRegion 當輸入）

    // 回傳（建議回傳 edgeRegion 或 edgeBand，看你後續要偵測什麼）
    return edgeRegion.Clone();
}
```

### 額外加速與穩定建議
- **Contours 數量仍多**：在找 largestIdx 前加濾波：
  ```csharp
  var filteredContours = contours.Where(c => Cv2.ContourArea(c) > 1000).ToArray();  // 濾掉小雜訊
  // 然後用 filteredContours 找 largest
  ```
- **erodeKernel 大小**：從 15~30 調，越大藍色環越窄，但別太大導致斷開。
- **如果 Step 5.5 還是慢**：把 `ContourArea` 計算移到 FindContours 後的第一次迴圈就記錄面積，之後直接用。

### 預期結果
- Step 5.5：機殼外框白、內部全黑、外部全黑（乾淨）。
- Step 8：藍色窄環（內緣帶），紅色點膠位置應落在環內。
- 例外消失：因為所有 Mat 尺寸統一為 resized。
- 時間大幅縮短：開運算 + 濾小輪廓後，contours 應從數萬降到數十。

執行後如果 Step 8 的環帶還是太寬/有雜訊，或時間仍長，告訴我新的 debug 圖樣子或 contours.Length 數量，我再幫你微調 kernel 大小或加額外濾波。

<img width="2000" height="1730" alt="image" src="https://github.com/user-attachments/assets/05b34598-20ee-4ced-b9fc-61bb245b2e5f" />

## 20260311

改用Convex Hull（以下簡稱hull），而非矩形去包覆中間的黑色面積。現階段在做環形ROI的優化，因為我們希望用hull分別膨脹和侵蝕後，得到外圈和內圈，再用外圈夾內圈去定義中間的區域為ROI（用綠色的線框起來的部份）。

<img width="2000" height="1730" alt="debug_11 Final" src="https://github.com/user-attachments/assets/938e6732-1a5f-476b-a034-25b78c0c4466" />

可以看到結果跟之前對比，定位到的ROI有更接近我們在70模組上定義的貼膠線軌跡。