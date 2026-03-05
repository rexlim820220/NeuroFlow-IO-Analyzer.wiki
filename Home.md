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

你的程式碼已經非常接近目標了，從你提供的最新圖片（藍色區域正是我們想要保留的「機殼內緣環形帶」，也就是點膠軌跡最可能出現的位置）來看，問題的核心在於：

- 你目前只畫了**最外層輪廓**（largestContour）作為 shellMask，沒有把內部的孔洞（方形/矩形空洞、螺絲孔等）填黑。
- 因此當你做 `Cv2.Erode(shellMask, innerMask, erodeKernel)` 時，侵蝕的是「有洞的實心區域」，導致 Subtract 後的 edgeBand 會包含很多內部孔洞周圍的邊緣，而不是只剩下外框內側的窄環。
- 這就是為什麼 Step 6~8 的結果仍有大量內部雜訊（而不是乾淨的藍色環）。

### 正確的做法：填黑所有內部孔洞（使用 hierarchy 遞迴處理）

因為你用了 `RetrievalModes.Tree`，所以 `hierarchy` 陣列記錄了輪廓的父子關係：
- 外層輪廓（largestIdx）的 Child 指向第一個內部孔洞
- 每個孔洞的 Next 指向下一個同層孔洞
- 有些孔洞內可能還有子輪廓（例如島狀物），需要遞迴處理

以下是**填黑內孔**的標準實作方式，直接插入你的程式碼中：

```csharp
// 在找到 largestIdx 之後，畫外輪廓 + 填黑所有內部孔洞

Mat shellMask = Mat.Zeros(resized.Size(), MatType.CV_8U);  // 注意：用 resized.Size()，因為後面都在小圖上操作

// 先畫最外層輪廓（白色填充）
Cv2.DrawContours(shellMask, contours, largestIdx, Scalar.White, -1);

// 遞迴填黑所有內部孔洞（從最外層開始往下找所有子輪廓）
void FillHoles(int parentIdx)
{
    int child = hierarchy[parentIdx].Child;
    while (child != -1)
    {
        // 填黑這個子輪廓（孔洞）
        Cv2.DrawContours(shellMask, contours, child, Scalar.Black, -1);

        // 如果這個孔洞裡還有子輪廓（島），繼續遞迴
        FillHoles(child);

        // 移到下一個同層孔洞
        child = hierarchy[child].Next;
    }
}

// 從最外層開始填孔
FillHoles(largestIdx);

Visualizer.Show(shellMask, "Step 5.5: 機殼 mask（已填黑所有內孔）");
```

把這段插入你原本的 Step 5 之後、Step 6 之前。

### 修正後的完整流程建議（重點修改部分）

```csharp
// ... 前面的 blurred, binary, cleanBinary, FindContours 都維持原樣 ...

// 找最大輪廓（外殼）
var largestIdx = 0;
double maxArea = 0;
for (int i = 0; i < contours.Length; i++)
{
    double area = Cv2.ContourArea(contours[i]);
    if (area > maxArea) { maxArea = area; largestIdx = i; }
}

// 建立 shellMask，並填黑所有內孔
using Mat shellMask = Mat.Zeros(resized.Size(), MatType.CV_8U);

// 畫外輪廓（填充白）
Cv2.DrawContours(shellMask, contours, largestIdx, Scalar.White, -1);

// 遞迴填黑內部孔洞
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

Visualizer.Show(shellMask, "Step 5.5: 機殼 mask（外白內黑，已填孔）");

// 現在再做侵蝕，得到內部實心區域
using var erodeKernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(15, 15));  // 建議加大一點，讓內緣帶更窄
using Mat innerSolid = new Mat();
Cv2.Erode(shellMask, innerSolid, erodeKernel);

// 內緣帶 = 外殼 - 內部實心 = 窄環
using Mat edgeBand = new Mat();
Cv2.Subtract(shellMask, innerSolid, edgeBand);

Visualizer.Show(edgeBand, "Step 8: 理想的內緣環帶（應該接近你標的藍色區域）");

// 應用到原始灰階圖，只保留內緣帶區域
using Mat edgeRegion = new Mat();
resized.CopyTo(edgeRegion, edgeBand);  // 注意這裡用 resized 而非 src

Visualizer.Show(edgeRegion, "Step 8.5: 只保留內緣帶的灰階圖");

// 接下來做 Canny、Close、找 glueContours 等
Mat edges = new Mat();
Cv2.Canny(edgeRegion, edges, 30, 100);  // 調整閾值看效果

using var closeKernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(3, 3));  // 可改回小一點
Cv2.MorphologyEx(edges, edges, MorphTypes.Close, closeKernel);

Cv2.FindContours(edges, out Point[][] glueContours, out _, RetrievalModes.External, ContourApproximationModes.ApproxSimple);

// 篩選 + 畫最終 glueMask
using Mat glueMask = Mat.Zeros(resized.Size(), MatType.CV_8U);
foreach (var cnt in glueContours)
{
    double length = Cv2.ArcLength(cnt, true);
    double area = Cv2.ContourArea(cnt);
    if (length > 800 && area / length < 8)  // 篩細長環狀
    {
        Cv2.DrawContours(glueMask, new[] { cnt }, -1, Scalar.White, -1);
    }
}

Visualizer.Show(glueMask, "Step 9: 篩選後的膠軌跡 mask");
Cv2.ImWrite("debug_glue_track_final.png", glueMask);

// 如果你要回傳給後續缺陷偵測，建議回傳 edgeRegion 或 glueMask
return edgeRegion.Clone();  // 或 glueMask.Clone()，看你後續要怎麼用
```

### 幾個常見調整提示
- **erodeKernel 大小**：10×10 可能太小，導致內緣帶太寬（包含內部雜訊）。建議從 15×15 開始調，越大藍色環越窄。
- **如果藍色環還是太寬或有斷裂**：可以在 Subtract 前對 innerSolid 做一點膨脹（Dilate），讓邊界更精準。
- **如果內部仍有小島沒填黑**：檢查 hierarchy 是否正確（可以用 `Visualizer.Show` 單獨畫 hierarchy[ largestIdx ].Child 的輪廓來 debug）。
- **resize 比例**：你寫 `Cv2.Resize(src, resized, new Size(src.Width * scale, src.Height * scale))`，但 scale < 1，應該是 `(int)(src.Width * scale)`，不然會出錯或變奇怪。

把「填黑內孔」的遞迴函式加進去後，Step 5.5 的 shellMask 應該會變成「外框白、內部全部黑」的乾淨機殼 mask，後續 Subtract 才會得到你想要的藍色窄環。

執行後 debug 圖還是怪怪的，以下是 Step 5.5 的 shellMask 的圖:

<img width="1538" height="1149" alt="image" src="https://github.com/user-attachments/assets/449d1577-362b-4116-a476-668c50c2eafe" />

雖然內部全部黑了，但是外框外的部分沒有完全去除。我們要的是圖中藍色的部分，其中點膠的長條內緣帶以紅色表示。就是這兩個部分所在的連通體區塊要保留而已，其餘部分都要塗嘿。而且Step 5.5的執行時間太久了(經過了355.5329927秒 )。

然後程式在跳出ImageProcessor後，返回Program.cs執行`using var rawImg = processor.AlignImage(path);`時，會出現未處裡的例外狀況「OpenCvSharp.OpenCVException: 'size() == mask.size()'」。