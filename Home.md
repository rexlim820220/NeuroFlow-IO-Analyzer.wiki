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

### ImageProcessor.cs 的問題分析與調整
你的 ImageProcessor 模組邏輯基本上是合理的，但有幾個關鍵問題導致「原本正的圖像被旋轉成歪的」：

1. **MinAreaRect 的角度計算不穩健**：MinAreaRect 會計算包圍最大輪廓的最小矩形，但你的機殼雖然近似矩形，卻有內部孔洞、螺絲等細節，導致計算出的角度不是完美的 0 度（即使圖像是正的，也可能有輕微偏差，如 0.1~1 度）。你的代碼還額外調整角度（如果寬 < 高 加 90；>45 減 90 等），這在邊界情況下容易過度修正，造成不必要的旋轉。

2. **Otsu 二值化不夠適應**：全局 Otsu 在高解析度 5K 圖像上容易受局部照明或紋理影響，導致輪廓破碎或多餘，進而影響 MinAreaRect 的準確性。

3. **Masking 邏輯小問題**：在旋轉後重新二值化和找輪廓是好的，但 RetrievalModes.External 只找外輪廓，忽略了 hierarchy 的樹狀結構，可能導致內部孔沒正確填黑。另外，Dispose 只釋放部分資源，建議用 using 包更多。

4. **整體**：沒有檢查角度是否足夠小就強制旋轉；平移計算依賴 src.Size()，但如果圖像不是方形，可能中心偏移。

**調整建議**：
- 加入角度閾值：如果 |angle| < 5 度，就跳過旋轉（假設小偏差是噪音）。
- 用 AdaptiveThreshold 取代 Otsu，提高二值化魯棒性。
- 優化 masking：用 RETR_TREE 保持 hierarchy，確保填黑所有子輪廓。
- 加 debug 輸出：用 Cv2.ImWrite 保存中間圖像檢查。
- 記憶體：用更多 using 塊。

這裡是調整後的 ImageProcessor.cs 完整代碼（我標註了變更處）：

```csharp
using System;
using OpenCvSharp;
using Point = OpenCvSharp.Point;

namespace GlueInspection.Core
{
    public class ImageProcessor
    {
        public Mat AlignImage(string filePath)
        {
            using Mat src = Cv2.ImRead(filePath, ImreadModes.Grayscale);  // 使用 using 確保釋放
            if (src.Empty()) return new Mat();

            using var blurred = new Mat();  // 先模糊濾雜
            Cv2.GaussianBlur(src, blurred, new Size(5, 5), 0);

            using var binary = new Mat();
            // 變更：用 AdaptiveThreshold 取代 Otsu，提高適應性
            Cv2.AdaptiveThreshold(blurred, binary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.Binary, 11, 2);

            Point[][] contours;
            HierarchyIndex[] hierarchy;
            Cv2.FindContours(
                binary,
                out contours,
                out hierarchy,
                RetrievalModes.Tree,  // 保持 Tree 以處理內部孔
                ContourApproximationModes.ApproxSimple
            );

            if (contours.Length == 0) return src.Clone();  // 變更：返回 clone 避免修改原圖

            // 找最大輪廓
            var largestIdx = 0;
            double maxArea = 0;
            for (int i = 0; i < contours.Length; i++)
            {
                double area = Cv2.ContourArea(contours[i]);
                if (area > maxArea) { maxArea = area; largestIdx = i; }
            }
            var largestContour = contours[largestIdx];

            RotatedRect minRect = Cv2.MinAreaRect(largestContour);
            float angle = minRect.Angle;
            Console.WriteLine($"偵測到的角度: {angle}, 尺寸: {minRect.Size.Width}x{minRect.Size.Height}");

            // 變更：簡化角度調整，並加閾值檢查（如果 |angle| < 5，不旋轉）
            if (minRect.Size.Width < minRect.Size.Height) angle -= 90;  // 調整為寬 > 高
            if (Math.Abs(angle) < 5) angle = 0;  // 關鍵：小角度視為噪音，不旋轉

            using Mat rotated = new Mat();
            if (Math.Abs(angle) > 0)  // 只在需要時旋轉
            {
                using var M = Cv2.GetRotationMatrix2D(minRect.Center, angle, 1.0);
                // 平移到中心
                M.Set(0, 2, M.At<double>(0, 2) + (src.Width / 2.0 - minRect.Center.X));
                M.Set(1, 2, M.At<double>(1, 2) + (src.Height / 2.0 - minRect.Center.Y));
                Cv2.WarpAffine(src, rotated, M, src.Size());
            }
            else
            {
                src.CopyTo(rotated);  // 不旋轉，直接複製
            }

            // 旋轉後重新二值化
            using var rotatedBinary = new Mat();
            Cv2.AdaptiveThreshold(rotated, rotatedBinary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.Binary, 11, 2);

            Point[][] finalContours;
            HierarchyIndex[] finalHierarchy;
            Cv2.FindContours(
                rotatedBinary,
                out finalContours,
                out finalHierarchy,
                RetrievalModes.Tree,  // 變更：用 Tree 處理層級
                ContourApproximationModes.ApproxSimple
            );

            // 創建 mask
            using Mat mask = new Mat(src.Size(), MatType.CV_8UC1, Scalar.All(0));
            int finalLargestIdx = -1;
            double finalMaxArea = 0;
            for (int i = 0; i < finalContours.Length; i++)
            {
                double area = Cv2.ContourArea(finalContours[i]);
                if (area > finalMaxArea) { finalMaxArea = area; finalLargestIdx = i; }
            }

            if (finalLargestIdx != -1)
            {
                Cv2.DrawContours(mask, finalContours, finalLargestIdx, Scalar.All(255), thickness: -1);  // 填外緣白
                // 變更：正確填黑所有子輪廓（不限 parent == largest）
                for (int i = 0; i < finalContours.Length; i++)
                {
                    if (finalHierarchy[i].Parent == finalLargestIdx || finalHierarchy[i].Child != -1)  // 處理子孫層
                    {
                        Cv2.DrawContours(mask, finalContours, i, Scalar.All(0), thickness: -1);
                    }
                }
            }

            using Mat result = new Mat(src.Size(), MatType.CV_8UC1, Scalar.All(0));
            rotated.CopyTo(result, mask);

            // 加 debug 輸出檢查
            Cv2.ImWrite("debug_aligned.png", result);  // 保存檢查

            return result;
        }
    }
}
```

這些變更應該解決「無理旋轉」的問題。測試時，檢查 console 的角度輸出，如果總是小於 5，就不會轉。

### GlueInspector.cs 的問題分析與調整
你的 GlueInspector 模組無法偵測斷點，甚至找不到膠軌跡，主要是因為：

1. **膠軌跡分割不準**：代碼假設 alignedImg 是機殼 mask（僅實體區域），但 GetEdgeImage 中的 Cv2.Threshold(100) 是硬碼閾值，可能錯過膠軌跡（從你的樣本圖看，膠是細暗/亮線，灰階值可能 <100 或 >100，視照明）。另外，MorphologyEx Close with 15x15 kernel 太大，會閉合真實 gaps（e.g., 小斷點被黏合）。

2. **Contours 和 Edges 混用**：FindContours 在 binary (threshold 後) 上執行，但 Canny 在 binary 上（二值圖 Canny 效果差，因為已丟失梯度）。然後 DetectGaps 用 contours.Length >1 判斷 gaps，但這 contours 是機殼/雜訊的，不是專門的膠線。HoughLinesP 只畫線，但沒用來計算 gaps。

3. **沒有專門隔離膠軌跡**：膠是機殼「內緣」的環形線，但代碼沒定位內緣（e.g., 用內外輪廓差）。結果，contours 可能只抓到機殼邊，而不是膠。

4. **視覺化與邏輯**：DrawDetectedLines 只畫 Hough 線，但沒整合到 gaps 偵測。result.IsSuccess 依 contours.Length >1，但這邏輯錯（多 contours 可能只是雜訊，不是 gaps）。

5. **整體**：缺少 overflows 偵測（你的描述有，但代碼無）。也沒釋放所有資源。

**調整建議**：
- **膠軌跡分割**：用 AdaptiveThreshold 或 Otsu 在 alignedImg 上，強調線狀結構。用小 kernel close (e.g., 3x3) 只閉雜訊，不閉 gaps。
- **斷點偵測**：用 ConnectedComponents on 膠 binary mask，if 組件數 >1 (扣背景)，即有 gaps。或用 Hough 計算線端點距離。
- **Hough 整合**：用 Hough 找線段，計算相鄰線端點距離 > 閾值 (e.g., 20 pixels) 為 gaps。
- **視覺化**：標記 gaps 位置。
- 加 debug 輸出。

這裡是調整後的 GlueInspector.cs 完整代碼（聚焦 gaps，之後可加 overflows）：

```csharp
using System;
using System.Collections.Generic;
using OpenCvSharp;

namespace GlueInspection.Core
{
    public class GlueInspector
    {
        public InspectionResult DetectGaps(Mat alignedImg)
        {
            var result = new InspectionResult();
            result.DefectPoints = new List<Point>();  // 確保初始化

            using (Mat glueBinary = GetGlueBinary(alignedImg))  // 新：專門取膠 binary
            using (Mat edges = new Mat())
            {
                Cv2.Canny(glueBinary, edges, 30, 100);  // 變更：低閾值抓細線

                // 斷點偵測：用 ConnectedComponents
                Mat labels = new Mat();
                Mat stats = new Mat();
                Mat centroids = new Mat();
                int numComponents = Cv2.ConnectedComponentsWithStats(glueBinary, labels, stats, centroids);
                if (numComponents > 2)  // >1 主膠 + 背景 = 有 gaps (允許小雜訊)
                {
                    result.IsSuccess = false;
                    for (int i = 1; i < numComponents; i++)  // 從1開始，跳背景
                    {
                        int x = stats.At<int>(i, ConnectedComponentsTypes.Left);
                        int y = stats.At<int>(i, ConnectedComponentsTypes.Top);
                        int w = stats.At<int>(i, ConnectedComponentsTypes.Width);
                        int h = stats.At<int>(i, ConnectedComponentsTypes.Height);
                        if (w * h < 100) continue;  // 濾小雜訊
                        var rect = new Rect(x, y, w, h);
                        result.DefectPoints.Add(new Point(x + w / 2, y + h / 2));  // 中心點
                    }
                }

                // 備用：Hough 偵測 gaps
                LineSegmentPoint[] lines = Cv2.HoughLinesP(edges, 1, Math.PI / 180, 30, minLineLength: 20, maxLineGap: 5);
                // 計算 gaps：排序線段，檢查端點距離 > 20 pixels 為 gap
                // (這需要額外邏輯排序線段，可加 if 條件)

                // 視覺化
                result.ResultImage = new Mat();
                Cv2.CvtColor(alignedImg, result.ResultImage, ColorConversionCodes.Gray2Bgr);
                foreach (var defect in result.DefectPoints)
                {
                    Cv2.Circle(result.ResultImage, defect, 10, new Scalar(0, 0, 255), 5);  // 變更：用圓標 gaps (或 rectangle)
                }
                // 加 Hough 線畫上
                foreach (var line in lines)
                {
                    Cv2.Line(result.ResultImage, line.P1, line.P2, new Scalar(0, 255, 0), 2);  // 綠線顯示偵測線
                }

                // debug
                Cv2.ImWrite("debug_glue_edges.png", edges);
                Cv2.ImWrite("debug_glue_binary.png", glueBinary);
            }

            return result;
        }

        private Mat GetGlueBinary(Mat alignedImg)
        {
            using var binary = new Mat();
            // 變更：用 Adaptive 取膠 (假設膠是較暗/亮線，調 blockSize)
            Cv2.AdaptiveThreshold(alignedImg, binary, 255, AdaptiveThresholdTypes.GaussianC, ThresholdTypes.BinaryInv, 21, 5);  // Inv 假設膠暗

            using var kernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(3, 3));  // 變更：小 kernel 只閉雜訊
            Cv2.MorphologyEx(binary, binary, MorphTypes.Close, kernel);

            // 變更：篩選膠輪廓 (細長環形)
            Point[][] contours;
            HierarchyIndex[] hierarchy;
            Cv2.FindContours(binary, out contours, out hierarchy, RetrievalModes.External, ContourApproximationModes.ApproxSimple);

            using Mat glueMask = new Mat(alignedImg.Size(), MatType.CV_8U, Scalar.Black);
            foreach (var contour in contours)
            {
                var rect = Cv2.BoundingRect(contour);
                if (rect.Width > 50 && rect.Height > 50 && Cv2.ArcLength(contour, true) > 1000)  // 篩大環形膠
                {
                    Cv2.DrawContours(glueMask, new[] { contour }, 0, Scalar.White, -1);
                }
            }
            return glueMask;
        }
    }
}
```

**解釋調整**：
- 新增 GetGlueBinary：專門分割膠軌跡（用 Adaptive Inv 假設膠暗；篩長輪廓）。
- gaps 偵測：用 ConnectedComponents 找斷塊，濾小雜。
- Hough：保留但降低閾值，畫綠線 debug。
- 標記：用圓標中心（可改框）。

### 整體測試與下一步
- **測試**：在 Program.cs 跑 AlignImage 後傳給 DetectGaps，檢查 debug_*.png。調整 threshold/blockSize 根據你的 5K 圖 (e.g., 如果膠亮，用 Binary 而非 Inv)。
- **Overflows**：加到 DetectGaps，用 Cv2.DistanceTransform(glueBinary) 算 max dist > 閾值標記。
- **模型**：你的 Models.cs 應有 InspectionResult 定义 DefectPoints 和 IsSuccess。
- 如果仍問題，提供 debug 圖像或錯誤訊息，我可再調。

這些應該讓它偵測到膠曲線和 gaps！

---

```
// Program.cs

namespace GlueInspection.Core
{
    class Program
    {
        static void Main(string[] args)
        {
            var processor = new ImageProcessor();
            var inspector = new GlueInspector();

            string path = args.Length > 0 ? args[0] : "D:/GlueInspectionSystem/GlueInspection.Core/D5K2_1_NG.png";
            using var rawImg = processor.AlignImage(path);
            var checkResult = inspector.DetectGaps(rawImg);

            if(!checkResult.IsSuccess)
            {
                Console.WriteLine($"偵測到缺陷！數量：{checkResult.DefectPoints.Count}");
                if (checkResult.ResultImage != null)
                {
                    using var showImg = new Mat();
                    Cv2.Resize(checkResult.ResultImage, showImg, new Size(1024, 768));
                    Cv2.ImShow("Inspection Result (Red Boxes = Defects)", showImg);
                    Console.WriteLine("按下任意鍵關閉視窗...");
                    Cv2.WaitKey(0);
                    Cv2.DestroyAllWindows();
                }
            }
        }
    }
}
```

```
// Models.cs

namespace GlueInspection.Core
{
    public class InspectionResult : IDisposable
    {
        public bool IsSuccess { get; set; }
        public List<Point> DefectPoints { get; set; } = new();
        public Mat ResultImage { get; set; }
        public string Message { get; set; }
        public void Dispose()
        {
            ResultImage?.Dispose();
        }
    }
}
```