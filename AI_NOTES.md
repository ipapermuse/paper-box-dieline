# AI_NOTES — 給 AI 檢視薄紙盒刀模產生器

這份是給 Codex／Claude／其他 AI 直接讀 repo 用的地圖。先讀本檔，再讀 README 目前規格，最後讀 `index.html` 幾何核心；逐日決策與驗證證據在 CHANGELOG。不要只給通用紙盒檢查表，請針對目前程式碼逐項檢視。

## Repo 與 raw 連結

Repo 是公開的，預設分支 `main`，未登入可讀，不需要 zip。

- Repo：https://github.com/ipapermuse/paper-box-dieline
- 本檔 raw：https://raw.githubusercontent.com/ipapermuse/paper-box-dieline/main/AI_NOTES.md
- README raw：https://raw.githubusercontent.com/ipapermuse/paper-box-dieline/main/README.md
- CHANGELOG raw：https://raw.githubusercontent.com/ipapermuse/paper-box-dieline/main/CHANGELOG.md
- 主程式 raw：https://raw.githubusercontent.com/ipapermuse/paper-box-dieline/main/index.html
- 整包下載：https://github.com/ipapermuse/paper-box-dieline/archive/refs/heads/main.zip
- 線上版：https://paper-box.ipaper.workers.dev/

固定版本連結：把 raw 連結裡的 `main` 換成 commit SHA，就是永久版，不吃快取。例如上一版 12 欄自由格位拼圖 commit `6d58531288ac13f89c58d653b5f40d1aa43b5993`：

- https://raw.githubusercontent.com/ipapermuse/paper-box-dieline/6d58531288ac13f89c58d653b5f40d1aa43b5993/index.html
- https://github.com/ipapermuse/paper-box-dieline/commit/6d58531288ac13f89c58d653b5f40d1aa43b5993

檢視某一版時，請用 Lai 給的 commit SHA 組固定連結，重新讀取，不要用舊快取。Clone 後更新只要 `git pull`。

## 這工具裝什麼、做什麼結構

- 使用者 Lai，台中 iPaper 獨立書店；盒子裝 iPaper 自製文創：筆記本、書籤、卡片等，內徑就是商品尺寸。
- 生產機 FLUX Beambox 40W CO2，工作區 400×375mm；也輸出印刷刀模 SVG／DXF／PDF。
- 盒型 5 種：插舌盒（優先、最完整）、郵寄盒 Mailer、天地蓋盒、枕頭盒、信封 Envelope。抽屜盒已依 Lai 指示移除，不要建議加回。
- 原則：先 Lai 用得滿意，再做通用版本。Templatemaker 只參考成熟幾何，本工具專給 iPaper 與 Beambox，保留內徑＝商品尺寸、UCCU 紙厚條數、Beambox 圖層生產。

## 檔案地圖

- `index.html`：全部程式。HTML／CSS 界面在前，幾何核心在 `<script id="core">`，界面與輸出在第二個 `<script>`。單檔、純前端、無建置步驟。
- `README.md`：目前功能與規格，短版。
- `AI_NOTES.md`：本檔，給 AI 的地圖與檢視清單。
- `CHANGELOG.md`：逐日修改紀錄、決策原因、驗證證據、備份檔名、未驗證事項。README 太長拆出來的歷史都在這裡。
- `LICENSE`：MIT，Copyright (c) 2026 iPaper。
- `samples/`：32 個範例刀模。檔名規則：`paper-box-<盒型>-inner<尺寸>-t<條數>pt-<版本>.svg` 是 CAD 刀模；`beambox-...svg` 是 Beambox 生產檔（CUT／SCORE、無文字）；`插舌盒150x60x100-CAD刀模.svg/.dxf/.pdf` 是 CAD 工業標準範例；envelope／mailer／lidbase／tuck 字樣對應盒型，inner 後數字是內徑，t9pt／t25pt 是紙厚條數。

## index.html 幾何核心段落

用函數名搜尋，不要依賴行號，行號會隨版本移動。

核心 script：`<script id="core">` 到 `module.exports` 為止，純幾何、無 DOM，可在 Node 直接 require 測試。匯出 `generate, layout, bbox, convertDims, maxOuter, flapParams, mailerParams, envelopeParams`。

- `convertDims(mode,L,W,H,t)`：內徑／外徑／摺線距換算。外徑＝內徑＋2t，摺線距＝內徑＋t。
- `maxOuter(type,dims)`：含上蓋／外套的最大外徑。
- `flapParams(o)`：插舌盒與枕頭盒參數與物理防呆。間隙 gap＝max(1,2t)；防塵翼深上限 L/2−gap；插舌深上限 H−gap；黏貼邊寬上限 min(30,W−gap)；黏貼角度下限動態；拇指孔與圓角 R 上限；舌間隙 auto＝t；缺口深 2t；肩部約 L×12%。
- `filletPts`／`arcFilletPts`：圓角取樣與真圓弧。
- `tuckBox(o)`：插舌盒一件式淨。面板順序黏貼邊／正面／側面／背面／側面，上下插舌與防塵翼，轉角梯形讓位，拇指孔半圓缺口。
- `tray(L,W,H,label,t)`：天地蓋單件盤體，黏耳梯形與根部階梯讓位。
- `mailerParams(o)`／`mailer(o)`：郵寄盒。L 正面寬、W 厚度、H 正面高；蓋片深＝W＋overlap＋2t；防塵翼梯形、底牆黏耳、拇指孔在正面頂邊。
- `pillow(o)`：枕頭盒弧形摺線，弧深隨紙厚，黏貼邊走物理防呆。
- `envelopeParams(o)`／`envelope(o)`：經典菱形信封。中央 W×H，左右翼深 W/2，上下翼深 H/2＋overlap，overlap 預設 12.5＋2t，翼尖圓角 R7＋t，摺線角落縮 t。
- `generate(type,o)`：盒型分派。天地蓋在此組下盒與上蓋，上蓋摺線距每邊＋(t+1)，套合每邊 1mm 另計紙厚；下盒牆高 auto H×0.65、上蓋 auto H×0.45。
- `layout(pieces,bleed)`：多件排版、畫布尺寸、頁腳說明區，最小寬 282mm。

第二個 script 是界面與輸出，檢視時分清幾何與呈現：

- `opts()`：讀欄位組參數，出血上限＝最小面板/6、下限 0.5mm，小面板自動縮出血並標 auto。
- `offsetPoly`／`cleanOffset`：出血與 kerf 外輪廓偏移，聯集去自交只留外環。
- `hatchSegs`：GLUE 45 度剖面線直接算線段，不用 clipPath。
- `dimGeometry`／`dustDimExtra`：CAD 尺寸線、箭頭、延伸線、分段鏈、防塵翼獨立尺寸線。
- `LAYER_COL`／`layerOpen`：圖層顏色與 Illustrator／Inkscape 圖層標記。
- `paramOverlay`：圖上把手與 CAD 可填數字位置，只在預覽，下載不含。
- `buildSVG`／`buildDXF`／`buildPDF`：CAD 刀模輸出，實際 mm。
- `buildSheetSVG`／`sheetLayout`：紙張排模，格狀排模非緊湊 nesting。
- `buildBeamboxSVG`／`buildBeamboxDXF`／`buildBeamboxPDF`／`prodPaths`：Beambox 生產檔，CUT／SCORE／PERF／GUIDE，無文字標註。
- `buildPrintSheet`：列印 A4 討論圖，一頁黑白標縮放比例。
- `render`／`mountParamOverlays`／`mountPanelLabels`：主圖固定錨定、面板大字 overlay、所填即所得重繪。

## 尺寸、紙厚、出血參數

- 單位 mm／cm 可切，紙厚與 kerf 固定 mm；下載永遠實際 mm，1:1。數字最多小數一位。
- 內徑＝商品尺寸，預設模式；外徑＝內徑＋2t；摺線距＝內徑＋t。切換模式數字不動、重新解讀。
- 紙厚條數 caliper point：1 條＝0.0254mm。B03 六選項：9 條 0.2286、12 條 0.3048、16 條 0.4064、20 條 0.508、厚磅 25 條 0.635 預設、第六自填。選／填立即連動全部幾何與輸出。
- 出血預設 3mm，真偏移聯集；小面板自動縮並明寫。設計圖案要自己延伸到出血外。
- 插舌深預設 20mm、拇指孔 10mm、黏貼邊寬 15mm、黏貼角度 85°、圓角 auto 小圓角（42×42×21 厚磅約 R3.6，可自填 R15 或 0）。
- Beambox 邊距預設 5mm、件距 3mm、kerf 空白 0 自填量測值。

## 線型與圖層定義

CAD 刀模：

- CUT 紅 #FF0000，粗實線，切割。
- CREASE 藍 #0000FF，虛線，摺線／壓痕。
- BLEED 洋紅 #FF00FF，點劃線，出血，參考不切。
- GLUE 橘 #FF8000，45 度剖面，黏貼邊。
- DIM 綠 #00A000，尺寸標註，參考不加工。
- TEXT 灰 #808080，中英文說明，參考，雷射前關閉。

Beambox 生產檔：CUT 紅、SCORE 藍刻痕、PERF 洋紅虛線切、GUIDE 綠參考關閉輸出。匯入 Beam Studio 選 Layer 保留圖層名，選 Color 會變色碼名。

尺寸顯示照 CAD 工業標準：尺寸線、箭頭、延伸線、分段標註、總寬總高、R 標示，數字無框、只顯示一次、可手填連動。不要建議改回紅色大框。

## 界面決策不要推翻

- 工作流程三步：填商品尺寸 → 圖上拖拉／手填進階調整 → A09 下載或列印 A4。A07 數字欄只是備用。
- 主圖固定，翼片配合主圖；黏貼邊把手在外側，往外拉變寬、往內拉變窄，把手跟滑鼠。
- L 形人體工學版面（F/Z pattern）：左上 B04 主工作區、右上次要控制、右下 A09 下載終點、左下低頻工具；不是左右二大欄位，B04 不 sticky、不滿屏高。
- 12 欄自由格位拼圖：每格含 B04 拖到格位佔位、其他擠下去、原位留空，每格 1–12 欄放大縮小，B04 右下角可拉圖高；不是順序重排。A04／B02 可左右排或上下排。
- 面板主標籤大字加粗，防塵翼等小標籤維持小字。
- 說明長文預設收起，不佔 4K 一屏。

## 請逐項檢視

1. 尺寸算式：內外徑、摺線距、天地蓋套合、Mailer 蓋片跨厚度，逐盒型驗算一個案例。
2. 紙厚補償：轉角梯形、舌間隙、缺口深、防塵翼階梯、黏耳讓位，換 9 條與 25 條展開尺寸是否合理連動。
3. 摺線與切割線分層：CUT／CREASE／BLEED／GLUE／DIM／TEXT 是否混線，生產檔是否誤含標註文字。
4. 黏貼邊：寬度、角度、尾端形狀、是否蓋到印刷區、摺下是否頂住對面面板。
5. 出血：真偏移聯集、小面板自動縮、凹口橋接是否自交或重覆。
6. 物理防呆：防塵翼兩邊合計、插舌深、拇指孔、R 角、Mailer overlap 與 dust 上限是否符合摺合物理。
7. 輸出尺寸：SVG／DXF／PDF 是否實際 mm，Beambox 400×375 畫布與排不下擋下載是否正確。
8. 界面：圖上把手方向、主圖固定、CAD 尺寸手填連動、12 欄拼圖拖放是否符合上面決策。

## 未驗證，先明說

- 全部盒型尚未實機試切試摺完成校準，SCORE 功率速度、kerf、焦距、紙面固定待廢紙試切。
- Beam Studio Layer 模式圖層名保留待實機回報，顏色分層是備援。
- 枕頭盒、信封圖上把手較少；紙張排模是格狀非緊湊 nesting。
