# 薄紙盒刀模產生器 Paper Box Dieline

**Company website / 公司網站:** [iPapershop](https://ipapershop.com.tw) — built by iPaper®, Taichung, Taiwan (24.183177, 120.647252). / 由台灣台中 iPaper® 製作（店面 GPS：24.183177, 120.647252）。

![banner](banner.png)


**Trademark / 商標:** iPaper® is a registered trademark in Taiwan. Code and content may be reused under their license; the iPaper® name and logo may not be used to imply origin or endorsement. / iPaper® 為台灣註冊商標；程式與內容可依其授權再利用，但不得使用 iPaper® 名稱或標誌冒充來源或背書。

**Keywords / 關鍵字:** paper box, dieline generator, tuck box, mailer box, lid and base, pillow box, envelope, packaging design, laser cutting, Beambox, SVG, DXF, PDF, caliper, stationery, Taiwan / 紙盒、刀模產生器、插舌盒、郵寄盒、天地蓋盒、枕頭盒、信封、包裝設計、雷射切割、紙厚、文具、台灣

給薄紙用的紙盒刀模產生器，專為 iPaper 與 FLUX Beambox 40W CO2 調校。純前端計算，尺寸不送伺服器。

線上版：https://paper-box.ipaper.workers.dev/

給 AI 檢視先讀 [AI_NOTES.md](AI_NOTES.md)；逐日修改紀錄在 [CHANGELOG.md](CHANGELOG.md)。本 README 只寫目前功能與規格。

## 盒型

1. 插舌盒 Tuck box：反向插舌、防塵翼、黏貼邊、拇指孔、圓角 R，圖上拖拉與 CAD 尺寸手填最完整。
2. 郵寄盒 Mailer：厚信封式，商品 L 正面寬、W 厚度／深、H 正面高；蓋片深＝W＋overlap＋2×紙厚，跨頂蓋住正面。
3. 天地蓋盒 Lid and base：下盒＋上蓋兩件，上蓋套合每邊另加 1mm 並計紙厚。
4. 枕頭盒 Pillow box：弧形摺線、側邊黏貼邊。
5. 信封 Envelope：經典菱形，只填 W 信封寬 × H 信封高，L 不使用；左右翼深 W/2，上下翼深 H/2＋overlap，overlap 預設 12.5mm，翼尖圓角預設 R7。

抽屜盒已移除，不要再加回。

## 尺寸定義

- 先選單位 mm／cm，再選內徑或外徑。預設內徑。
- 內徑＝要裝商品的尺寸；外徑＝含紙厚、盒子最外面的尺寸。
- 外徑＝內徑＋2×紙厚；摺線距＝內徑＋紙厚＝外徑−紙厚。刀模幾何用摺線距計算。
- 切換內徑／外徑時，填的數字不動，改以新模式解讀，另一邊連動換算；換紙厚時目前模式固定、另一邊連動。
- 內徑是剛好貼合，想好裝，每邊自己加 0.5–1mm。
- 數字最多小數點一位，例如 21.5；換算表顯示到千分位。
- 下載 SVG／DXF／PDF 永遠是實際 mm，1:1。

## 紙厚 caliper

「條」是 caliper point（pt），也叫 mil。1 條＝0.001 英吋＝0.0254mm。

B03 紙厚六個選項，只有第六個自填：

1. UCCU Paper 9 條（0.2286mm）
2. 12 條（0.3048mm）
3. 16 條（0.4064mm）
4. 20 條（0.508mm）
5. UCCU Paper 厚磅 25 條（0.635mm，預設）
6. 自填紙厚（填條或 mm）

選預設或自填都立即連動內外徑、摺線距、轉角梯形讓位、物理防呆、紙張排模、Beambox 與下載檔。紙厚不是裝飾欄位。

## 幾何與物理防呆

- 每個轉角先檢查摺起來會不會卡紙厚，再決定刀模形狀。
- 插舌每邊間隙 auto＝紙厚；肩部梯形缺口深 2×紙厚；插舌摺線兩端縮短並向蓋內移；防塵翼梯形階梯讓位隨紙厚連動。
- 防塵翼兩邊摺下加起來要小於正面寬：防塵翼深上限＝L/2−間隙，間隙＝max(1mm, 2×紙厚)。
- 插舌深、黏貼邊寬與角度、拇指孔、圓角 R 都有物理上限，拖拉與手填自動夾住。
- 插舌深預設 20mm、拇指孔 10mm、黏貼邊角度 85°、圓角 auto 小圓角；都可調。
- 天地蓋黏耳、Mailer 防塵翼與黏耳、信封摺線角落都有紙厚梯形讓位。

## 界面工作流程

1. 第一步商品尺寸：填要裝商品的 L／W／H，刀模圖即時出來；點欄位，立體圖高亮對應位置。
2. 第二步圖上進階調整：在刀模圖上拖金色把手，或直接點 CAD 尺寸數字手填；所看到就是所修改。A07 進階參數數字欄是備用，同步連動。
3. 第三步確定圖後：A09 在刀模圖附近下載 SVG／DXF／PDF，或列印 A4 討論圖。

- 主圖固定：拉黏貼邊、插舌、防塵翼時主面板位置與比例不動，翼片配合主圖伸縮。
- 尺寸顯示照 CAD 工業標準：尺寸線、箭頭、延伸線、分段標註、總寬總高、R 標示；數字無框，每個尺寸只顯示一次。
- 正面、側面、背面、上蓋、下蓋等主面板字放大加粗，不隨圖縮小。
- L 形人體工學版面（F/Z pattern）：左上 B04 主工作區（8 欄）、右上次要控制（A01/A04/B03/A06/A02/A03）、右下 A09 下載終點（與 B04 下緣對齊）、左下低頻工具（B02/A07/A05/A08/Beambox/A11）。不是左右二大欄位。
- 12 欄自由格位拼圖：每格含 B04 都可拖到任意格位佔位、其他的擠下去、原位留空；每格 1–12 欄放大縮小，B04 右下角還可拉圖高；A04／B02 可左右排或上下排；排列保存（localStorage v10），重置回 L 形預設。
- 先以 Lai、iPaper、Beambox 與 4K 螢幕用得滿意為準，再做通用版本。
- 中英文切換 ZH/EN：頁首右上「中文／EN」切換主要界面文字（標題、工作流程、面板、欄位、按鈕、動態資訊列），選擇存 localStorage `paper-box-lang`，重載保留；刀模圖標籤維持中英文雙語。

## 圖層與線型

CAD 刀模 SVG 圖層，匯入 Beam Studio 請選 Layer 不要選 Color，圖層名才保留：

- CUT 紅 #FF0000：切割線
- CREASE 藍 #0000FF：摺線／壓痕線
- BLEED 洋紅 #FF00FF：出血線，外輪廓真偏移，聯集去自交；小面板自動縮出血並明寫 auto
- GLUE 橘 #FF8000：黏貼邊，45 度剖面
- DIM 綠 #00A000：尺寸標註，參考，不加工
- TEXT 灰 #808080：中英文說明，參考，雷射前關閉

DXF 單位 mm（$INSUNITS=4），圖層同名。PDF 黑白向量、實際 mm、標題欄、50mm 校正尺；PDF 標籤英文，SVG 標籤中英文雙語。

出血預設 3mm，設計圖案要自己延伸到出血外；工具畫出血線，不產生滿版圖案。

## Beambox 生產模式

- 機器 FLUX Beambox 40W CO2，工作區 400×375mm，邊距預設 5mm、件距 3mm。
- 生產檔圖層 CUT 紅、SCORE 藍、PERF 洋紅、GUIDE 綠；不含 DIM、BLEED、GLUE 剖面與文字。
- 加工順序先 SCORE 後 CUT，GUIDE 關閉輸出。
- kerf 空白＝0 不補償，自己填量測值；外輪廓外偏移 kerf/2，摺線不偏移；不要在 LightBurn 再開 kerf offset。
- 排不下會擋下載，避免漏件。預設不旋轉保絲向，可開旋轉 90° 並明標絲向改變。
- SCORE 功率速度、kerf、焦距、紙面固定尚未實機校準，要廢紙試切，不給假參數。

## 紙張排模

- A4 直／橫、A3 直／橫、SRA3 直／橫、自訂寬高；邊距預設 5mm、間距 3mm。
- 即時顯示一張幾套、欄×列、利用率與全部規格比較，可下載排滿一張的生產 SVG。
- 目前是格狀排模，不是緊湊 nesting；要緊湊在 Beam Studio 排。信封可自動斜放省紙，絲向跟著轉。

## 列印 A4 討論圖

A09「列印 A4 討論圖」：刀模圖＋CAD 尺寸＋標題欄一頁 A4 黑白，自動直／橫向，標內外徑、紙厚、展開尺寸與縮放比例；非 1:1 明寫尺寸以圖上數字為準。生產仍用 SVG／DXF／Beambox 實際 mm 檔。

## 檔案

- `index.html`：完整前端，幾何核心在 `<script id="core">`，可 Node 測試；核心函數地圖見 AI_NOTES.md。
- `README.md`：目前功能與規格。
- `AI_NOTES.md`：給 AI／Codex／Claude 檢視的檔案地圖、參數、線型與 raw 連結。
- `CHANGELOG.md`：逐日修改紀錄與驗證證據。
- `samples/`：範例刀模 SVG／DXF／PDF，檔名含盒型、內外徑尺寸與紙厚條數。
- `LICENSE`：MIT，Copyright (c) 2026 iPaper。

## 限制與未驗證

- 尚未完成全部盒型實機試切試摺校準；成敗以同紙厚試切、摺合、量成品內外徑為準。
- Beam Studio 圖層名在 Layer 模式是否完整保留，仍待實機回報確認；顏色分層是備援。
- 枕頭盒與信封的圖上把手較少，進階參數主要用欄位調整。
- 模數估算未計咬口與刀模廠排版規則，僅估算。
