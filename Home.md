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

ImageProcessor.cs的內容是這樣的:
```
using System;
using OpenCvSharp;
using Point = OpenCvSharp.Point;

namespace GlueInspection.Core
{
    public class ImageProcessor
    {
        public Mat AlignImage(string filePath)
        {
            Mat src = Cv2.ImRead(filePath, ImreadModes.Grayscale);
            if (src.Empty()) return new Mat();

            using var binary = new Mat();
            Cv2.Threshold(src, binary, 0, 255, ThresholdTypes.Binary | ThresholdTypes.Otsu);

            Cv2.FindContours(
                binary,
                out Point[][] contours,
                out HierarchyIndex[] hierarchy,
                RetrievalModes.Tree,
                ContourApproximationModes.ApproxSimple
            );
            if (contours.Length == 0) return src;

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
            Console.WriteLine($"偵測到的角度: {minRect.Angle}, 尺寸: {minRect.Size.Width}x{minRect.Size.Height}");

            if (minRect.Size.Width < minRect.Size.Height) angle += 90;
            if (angle > 45) angle -= 90;
            if (angle < -45) angle += 90;

            Mat rotated = new Mat();
            var M = Cv2.GetRotationMatrix2D(minRect.Center, angle, 1.0);

            M.Set(0, 2, M.At<double>(0, 2) + (src.Width / 2.0 - minRect.Center.X));
            M.Set(1, 2, M.At<double>(1, 2) + (src.Height / 2.0 - minRect.Center.Y));
            Cv2.WarpAffine(src, rotated, M, src.Size());

            using var rotatedBinary = new Mat();
            Cv2.Threshold(rotated, rotatedBinary, 0, 255, ThresholdTypes.Binary | ThresholdTypes.Otsu);
            Cv2.FindContours(
                rotatedBinary,
                out Point[][] finalContours,
                out HierarchyIndex[] finalHierarchy,
                RetrievalModes.External,
                ContourApproximationModes.ApproxSimple
            );

            Mat mask = new Mat(src.Size(), MatType.CV_8UC1, Scalar.All(0));
            int finalLargestIdx = -1;
            double finalMaxArea = 0;
            for (int i = 0; i < finalContours.Length; i++)
            {
                double area = Cv2.ContourArea(finalContours[i]);
                if (area > finalMaxArea) { finalMaxArea = area; finalLargestIdx = i; }
            }

            if (finalLargestIdx != -1)
            {
                Cv2.DrawContours(mask, finalContours, finalLargestIdx, Scalar.All(255), thickness: -1);

                for (int i = 0; i < finalContours.Length; i++)
                {
                    if (finalHierarchy[i].Parent == finalLargestIdx)
                    {
                        Cv2.DrawContours(mask, finalContours, i, Scalar.All(0), thickness: -1);
                    }
                }
            }

            Mat result = new Mat(src.Size(), MatType.CV_8UC1, Scalar.All(0));
            rotated.CopyTo(result, mask);

            M.Dispose();
            mask.Dispose();
            rotated.Dispose();

            return result;
        }
    }
}

```

該代碼仍無法處裡我的需求，它原本偏正，但是「扶正」行為卻把它給調歪了。

接下來是GlueInspector.cs的內容:

```
using System;
using OpenCvSharp;

namespace GlueInspection.Core
{
    public class GlueInspector
    {
        private Point[][] contours;
        private HierarchyIndex[] hierarchy;
        public InspectionResult DetectGaps(Mat alignedImg)
        {
            var result = new InspectionResult();
            using (Mat edges = GetEdgeImage(alignedImg))
            {
                using (Mat resultVisual = DrawDetectedLines(edges, alignedImg))
                {
                    result.ResultImage = new Mat();
                    Cv2.CvtColor(alignedImg, result.ResultImage, ColorConversionCodes.GRAY2BGR);
                    if (contours.Length > 1)
                    {
                        result.IsSuccess = false;
                        foreach (var contour in contours)
                        {
                            var rect = Cv2.BoundingRect(contour);
                            Cv2.Rectangle(result.ResultImage, rect, new Scalar(0, 0, 255), 5);
                            result.DefectPoints.Add(new Point(rect.X, rect.Y));
                        }
                    }
                }
            }
            return result;
        }

        private Mat GetEdgeImage(Mat mInput)
        {
            Mat blurred = new Mat();
            Mat binary = new Mat();
            Mat edges = new Mat();

            Cv2.Threshold(mInput, binary, 100, 255, ThresholdTypes.Binary);

            using var kernel = Cv2.GetStructuringElement(MorphShapes.Rect, new Size(15, 15));
            Cv2.MorphologyEx(binary, binary, MorphTypes.Close, kernel);
            
            Cv2.FindContours(binary, out contours, out hierarchy, RetrievalModes.External, ContourApproximationModes.ApproxSimple);

            Cv2.Canny(binary, edges, 50, 150);

            blurred.Dispose();
            binary.Dispose();

            return edges;
        }

        private Mat DrawDetectedLines(Mat edges, Mat baseImg)
        {
            Mat resultMat = new Mat();
            Cv2.CvtColor(baseImg, resultMat, ColorConversionCodes.GRAY2BGR);

            LineSegmentPoint[] lines = Cv2.HoughLinesP(
                edges,
                1,
                Math.PI / 180,
                50,
                minLineLength: 20,
                maxLineGap: 10
            );

            foreach (var line in lines)
            {
                Cv2.Line(resultMat, line.P1, line.P2, new Scalar(0, 0, 255), 2);
            }
            return resultMat;
        }
    }
}

```

我想問位甚麼光靠這兩個模組，無法順利地將斷點成功的標記出來呢?她甚至連原本的那一條曲線都找不到。