# CHANGELOG — 薄紙盒刀模產生器

逐日修改紀錄。README 只放目前功能與規格；歷史決策、驗證證據、備份檔名與未驗證事項都在這裡。

## 2026-12-18 初版與 Beambox 生產模式

- 初版盒型曾含插舌盒、抽屜盒、天地蓋盒、枕頭盒；抽屜盒後來依 owner 指示移除，改做郵寄盒 Mailer，並新增信封 Envelope，目前共 5 種盒型。
- 定下內徑＝要裝商品尺寸、外徑＝含紙厚最外尺寸、摺線距＝內徑＋紙厚；紙厚以條（caliper point / pt / mil）計，1 條＝0.0254mm，UCCU Paper 9 條＝0.2286mm、厚磅 25 條＝0.635mm。
- CAD 工業標準輸出：CUT／CREASE／BLEED／GLUE／DIM／TEXT 圖層，SVG／DXF／PDF 實際 mm，尺寸標註、標題欄、絲向、50mm 校正尺。
- 生產機更正為 FLUX Beambox 40W CO2，工作區 400×375mm；生產檔 CUT／SCORE／PERF／GUIDE，kerf 自填量測值，SCORE 功率速度未實機校準，不給假參數。
- 未驗證：未實機試切試摺前，厚卡摺線位移、kerf、SCORE 與套合鬆緊都要廢紙試切校準。

## 2026-12-18 單位 mm／cm（owner 指出沒寫）
- 所有尺寸欄位標單位：L／W／H、黏貼邊、出血、邊距、間距可切換 mm（公釐）／cm（公分），1 cm = 10 mm；切換時欄位數字自動換算，盒子尺寸不變（150 mm ↔ 15 cm）。
- 紙厚（條/pt/mm）與 kerf（mm）太小，固定 mm 標示不切換；常用尺寸、紙張尺寸、工作區 400×375 都標 mm。
- 換算表與資訊列跟著選的單位顯示；下載 SVG／DXF／PDF 永遠實際 mm。

## 2026-12-18 LWH 立體圖（owner 要求尺寸欄位標立體圖）
- 尺寸區內徑／外徑說明下方、L／W／H 輸入欄上方，新增立體盒圖（正面、上面、右側面，隱藏邊虛線）。
- 三邊尺寸線標示：L 正面寬（正面下邊）、W 深（右下斜邊往後）、H 高（正面左邊），附雙箭頭與目前填的數字、單位。
- 圖標題與數字即時連動：切換內徑／外徑標題同步（內徑=盒內裝東西的空間、外徑=含紙最外面的尺寸），改數字或切 mm／cm 時標籤同步更新（syncLwh，render 時呼叫）。
- 備份：index.html.bak-20261218-lwh3d / worker.js.bak-20261218-lwh3d 可還原。

## 2026-12-18 SVG 中文亂碼與圖層獨立開關（owner 匯入 Beam Studio 回報）
- 問題：CAD SVG 中文標籤在 Beam Studio 無中文字型變方框，且全黑同色無法分圖層點掉。
- 下載 SVG／DXF 標籤一律英文（FRONT／SIDE／BACK／GLUE／TUCK／DUST FLAP／GRAIN、INNER／OUTER、CALIPER），預覽畫面仍中文；實測 owner 案例內徑 41×41×21、9 條產出 SVG 中文字元 0。
- SVG 圖層以顏色分開（Beam Studio 以顏色分層）：CUT 紅 #ff0000、CREASE 藍 #0000ff、BLEED 洋紅 #ff00ff、GLUE 橘 #ff8000、DIM 綠 #00a000（尺寸標註，參考）、TEXT 灰 #808080（標籤，參考）。在 Beam Studio 點眼睛關掉 DIM／TEXT 就不雷射。
- TEXT 圖層預設關閉：SVG 檔案中 `display:none` 隱藏，頁面有選單可改「顯示英文標籤」；DXF TEXT 圖層預設關（色號 -8），其餘 CUT 1／CREASE 5／BLEED 6／GLUE 2／DIM 3。
- Beambox 生產 SVG 本來就完全沒有文字與標註（實測 text 標籤 0），上機優先用生產檔；CAD SVG 是看圖／印刷用，匯入雷射軟體前關 DIM／TEXT／BLEED／GLUE，只留 CUT＋CREASE。
- 範例：samples/paper-box-tuck-inner41x41x21-t9pt-fixed.svg；備份 index.html.bak-20261218-textlayer / worker.js.bak-20261218-textlayer 可還原。
- 未驗證：未在 Beam Studio 實機匯入確認隱藏圖層行為（display:none 在部分軟體可能仍匯入為關閉圖層）；若仍出現，點 TEXT／DIM 圖層眼睛關閉即可，顏色已分開不會混到 CUT。

## 2026-12-18 下載 SVG 白色底蓋掉分層（owner 匯入 Beam Studio 回報）
- 問題：下載 SVG 刀模匯入 Beam Studio，出現 #FFFFFF 與 #000000 圖層，白色底圖框蓋住刀模、無法顏色分層（截圖圖層：#000000／#FFFFFF／#00A000／#FF0000／#0000FF／#FF8000／#FF00FF）。
- 根源：下載 SVG 有全版白色底矩形（rect 100% fill white）、標題欄白填、DIM 文字白描邊暈影；部分 path 沒寫 fill（預設黑填）、GLUE 剖面用 clipPath（可能被當黑色物件匯入）。
- 修法：下載 SVG（forFile）移除白色底、標題欄改 fill none、DIM 文字不加白描邊；所有 path/rect 明寫 fill="none"，只留線條以顏色分層（CUT 紅／CREASE 藍／BLEED 洋紅／GLUE 橘／DIM 綠／TEXT 灰）；GLUE 剖面線改 hatchSegs 直接算裁切線段，不用 clipPath/defs。網頁預覽仍白底＋中文，不受影響。
- TEXT＋DIM 預設都隱藏（display:none），頁面選單改「TEXT＋DIM 都隱藏（推薦）／顯示英文標籤＋尺寸標註」；DXF 的 DIM 圖層也預設關（色號 -3，TEXT -8）。
- 驗證（Node 實跑 4 盒型，owner 案例內徑 41×41×21、UCCU 9 條）：下載 SVG 顏色只剩 6 圖層色、無 white/#ffffff/#000000、無 100% 底圖、無 clipPath，全部 path/rect fill=none，DIM/TEXT 隱藏、CUT/CREASE 可見、無中文；labelLayer=on 時 DIM/TEXT 顯示且仍無白黑；預覽白底中文保留；DXF DIM -3／TEXT -8；Beambox 生產 SVG 無文字無白黑。ALL PASS。
- 範例：samples/paper-box-tuck-inner41x41x21-t9pt-nofill.svg（16,070 bytes）；備份 index.html.bak-20261218-nofill / worker.js.bak-20261218-nofill / README.md.bak-20261218-nofill 可還原。
- 部署：deploy True、subdomain True，線上首頁 200、57,582 bytes 與本機 index.html 逐字相同（cache-bust 抓取確認；不帶參數可能短暫吃舊快取，請強制重新整理），/health ok。未在 Beam Studio 實機匯入驗證，請 owner 強制重新整理後重新下載 SVG 刀模匯入，確認只剩紅/藍/洋紅/橘圖層、沒有白色底蓋住。

## 2026-12-18 說明文字中英文 TEXT 圖層（owner：說明的部份沒有圖層、可以中英文）
- 下載 SVG 說明全部中英文雙語、獨立 TEXT 灰色圖層（#808080）：面板標籤兩行（正面／FRONT、黏貼邊／GLUE…）、絲向 GRAIN、件名展開 BLANK、50mm 校正尺 CHECK、標題欄（內徑 INNER／外徑 OUTER、紙厚 CALIPER、出血 BLEED、比例 SCALE、單位 UNIT）、圖層說明 NOTES 三行（不雷射 DO NOT CUT）。字型 Noto Sans TC／Microsoft JhengHei／PingFang TC；Beam Studio 缺中文字型時中文可能方框、英文仍可讀，瀏覽器／Inkscape 正常。DXF／PDF 字型限制標籤仍英文。
- 三段開關：off 預設 TEXT＋DIM 都隱藏（display:none，最安全不加工，但 Beam Studio 匯入可能直接丟掉隱藏圖層、看不到可點）；text 保留 TEXT 圖層可見、DIM 隱藏，Beam Studio 看得到灰色 TEXT 圖層，雷射前點眼睛關掉就不加工（FLUX 官方：隱藏圖層排除在任務外）；on TEXT＋DIM 全顯示看圖。DXF 圖層開關同步（off TEXT -8／DIM -3、text TEXT 8／DIM -3、on 8／3）。
- Beambox 生產 SVG 無任何文字（實測 text 標籤 0、中文 0），上機優先用生產檔。
- 驗證（Node，owner 案例內徑 41×41×21、UCCU 9 條）：三模式雙語標籤／說明／標題都在 TEXT 圖層、無白黑填充、CUT/CREASE 可見、TEXT/DIM 隱藏狀態正確、DXF 色號正確、預覽中文白底保留，ALL PASS。範例 samples/paper-box-tuck-inner41x41x21-t9pt-bitext.svg（text 模式）；備份 *.bak-20261218-bitext 可還原。
- 未驗證：未在 Beam Studio 實機匯入確認 text 模式灰色圖層與眼睛開關，請 owner 強制重新整理、選「保留 TEXT 中英文說明圖層」下載匯入確認。

## 2026-12-18 TEXT 說明圖層改預設保留可見（owner 下載 42×42×21 回報看起來沒有）
- 根源確認：owner 下載的 paper-box-tuck-inner42x42x21 SVG 裡 TEXT 與 DIM 都是 display:none，Beam Studio 匯入直接丟掉隱藏圖層，所以沒有說明圖層可點。
- 修法：labelLayer 預設改 text（保留 TEXT 中英文說明圖層灰色 #808080 可見、DIM 仍 display:none 隱藏），選單第一項標「預設保留」，off 改為手動選項並註明匯入後沒有說明圖層；opts 備援預設同步改 text；頁面說明與 SVG 檔頭註解同步更新。DXF 預設同步 TEXT 色號 8 可見、DIM -3 關。
- 提醒：TEXT 預設可見，匯入 Beam Studio 後雷射前要點灰色 TEXT 圖層眼睛關掉（隱藏圖層排除在加工任務外）；Beambox 生產 SVG 仍無任何文字，上機優先用生產檔。
- 驗證（Node 實跑頁面邏輯，owner 案例內徑 42×42×21、UCCU 9 條）：預設 labelLayer=text，產出 SVG 18,843 bytes，TEXT 圖層無 display:none、DIM 有 display:none，中英文 FRONT／正面、NOTES DO NOT CUT、灰色 #808080 都在，無白黑填充；DXF DIM -3／TEXT 8；Beambox 生產 SVG text 0、中文 0。ALL PASS。範例 samples/paper-box-tuck-inner42x42x21-t9pt-textdefault.svg；備份 *.bak-20261218-textdefault 可還原。
- 部署：deploy True、subdomain True，線上首頁 200、59,703 bytes 與本機 index.html 逐字相同，/health ok。未在 Beam Studio 實機匯入驗證，請 owner 強制重新整理後直接下載 SVG 刀模（不用改選單）匯入，確認灰色 TEXT 說明圖層出現、點眼睛能關掉不雷射。

## 2026-12-18 說明 NOTES 蓋到刀模（owner 截圖回報差一點、說明蓋到刀模）
- 根源：layout 畫布下方只留約 64mm（出血 3mm 時），說明 NOTES 三行定位在畫布底往上 52/45.5/39mm，正好壓到分段尺寸鏈（刀模底+13mm）與件名（刀模底+25mm）；標題欄第三行也溢出右邊被裁。
- 修法：layout 畫布高度擴大 +38mm 頁腳空白區，最小寬 282mm（小盒子 NOTES／標題欄不擠出圖框）；頁腳加 DIM 分隔線，順序為刀模→分段尺寸→件名→分隔線→說明 NOTES 三行→標題欄（右下）＋50mm 校正尺（左下），互不重疊。標題欄第三行縮短字級與文字（紙厚 CALIPER 9pt/0.2286mm・出血 BLEED 3mm・1:1・UNIT mm）不溢出。DXF／PDF 共用 layout，標題與校正尺同步下移不壓件名；Beambox 生產檔不變（無文字）。
- 驗證（Node 實跑頁面邏輯，owner 案例內徑 42×42×21、UCCU 9 條、出血 3mm）：4 盒型畫布 282mm 寬，插舌盒 282×278.69mm，刀模底 176.7、尺寸鏈 189.7、件名 201.7、分隔線 220.69、NOTES 首行 226.69（距件名 25mm）、標題欄 244.69，全部 PASS；小盒 20×20×10 畫布寬 282mm；出血 0／10mm NOTES 都距件名 >8mm；無白黑圖層色、DXF 標題在、PDF 正常、Beambox SVG 無文字。範例 samples/paper-box-tuck-inner42x42x21-t9pt-notesgap.svg（18,694 bytes）；備份 *.bak-20261218-notesgap 可還原。
- 部署：deploy True、subdomain True，線上首頁 200、60,185 bytes 與本機 index.html 逐字相同，/health ok。未在 Beam Studio 實機匯入驗證，請 owner 強制重新整理後重新下載 SVG 刀模匯入，確認說明在刀模下方空白區、不蓋刀模。

## 2026-12-18 Beambox 圖層名稱 GLUE（owner：#FF8000 改成他應該有的 GLUE）
- 根源：Beam Studio 匯入選 Color（顏色）時用色碼當圖層名（#FF8000）；FLUX 官方說明匯入 SVG 可選 Layer／Color／Single Layer，Layer 主要支援 Illustrator 預先定義圖層並保留原圖層結構（https://support.flux3dp.com/hc/en-us/articles/9909694991503-1-6-Layering-in-Beam-Studio）。
- 修法：CAD SVG 與 Beambox 生產 SVG 每層同時寫 Illustrator／Inkscape 圖層標記：`<g id="GLUE" data-name="GLUE" data-layer="GLUE" class="layer" i:layer="yes" inkscape:label="GLUE" inkscape:groupmode="layer"><title>GLUE</title><desc>GLUE 黏貼邊 glue flap</desc>`，根元素加 `xmlns:i="http://ns.adobe.com/AdobeIllustrator/10.0/"`；六層 CUT／CREASE／BLEED／GLUE／DIM／TEXT，生產檔 CUT／SCORE／PERF／GUIDE 同樣處理。顏色分層保留當備援（#FF0000=CUT、#0000FF=CREASE、#FF00FF=BLEED、#FF8000=GLUE、#00A000=DIM、#808080=TEXT；生產檔 #00A000=GUIDE）。
- 頁面與 SVG 檔頭註解明寫：匯入 Beam Studio 請選「Layer（圖層）」不要選「Color（顏色）」，圖層名稱才保留 GLUE 等，不會變色碼。
- 驗證（Node 實跑頁面邏輯，owner 案例內徑 42×42×21、UCCU 9 條）：兩段 script 語法 OK，六層 g/title/desc/i:layer/inkscape:label 全 PASS，XML 解析六層 id=data-name=inkscape:label=title、i:layer=yes，TEXT 可見 DIM 隱藏、無白底、顏色備援在，Beambox SVG CUT/SCORE 圖層名在且無 text 元素，ALL PASS。範例 samples/paper-box-tuck-inner42x42x21-t9pt-layername.svg（19,453 bytes）；備份 *.bak-20261218-layername 可還原。
- 部署：deploy True、subdomain True，線上首頁 HTTP 200、61,896 bytes 與本機 index.html 逐字相同，/health ok。未在 Beam Studio 實機匯入驗證 Layer 模式是否保留名稱（官方說主要支援 Illustrator），請 owner 強制重新整理後重新下載，匯入時選 Layer 確認圖層顯示 GLUE 而非 #FF8000；若仍顯示色碼，截圖回報，顏色對照仍可分層加工。

## 2026-12-18 黏貼邊尾端斜切少 5%（owner：因為要黏，尾部通常少約 5%，像 tuck 那樣）
- 定義：黏貼邊尾端（自由邊）長度 = 面板長 × 95%，上下各內縮面板長 2.5%，斜邊連回摺線根部，根部維持全長；黏貼邊寬（glue）不變。程式常數 `GLUE_TAPER=0.05`。
- 適用主黏貼邊：插舌盒（尾端 = H×95%）、抽屜盒外套（尾端 = W×95%）、枕頭盒右側黏貼邊（尾端 = H×95%）。CUT 外輪廓與 GLUE 剖面同形一起斜切，出血 offset 與 Beambox 生產檔由外輪廓自動跟著；天地蓋／抽屜內盤角落小耳朵（黏）未改。
- 頁面黏貼邊欄位標「尾端自動斜切少 5%」，各盒型說明同步註明。
- 驗證（Node 實跑，owner 案例內徑 42×42×21、UCCU 9 條、黏貼邊 15mm）：摺線距 H=21.229mm，插舌盒黏貼邊根部 21.23mm、尾端 20.17mm（95.0%），上下各內縮 0.53mm；抽屜外套尾端/根部 95.0%、枕頭盒 95.0%；4 盒型無 NaN；下載 SVG 含斜切點 M41.00 95.76 → L56.00 95.23、無方形黏貼邊角；Beambox 生產 SVG CUT 起點 M5.00 65.76 → L20.00 65.23 已斜切、無文字。範例 samples/paper-box-tuck-inner42x42x21-t9pt-gluetaper.svg（19,478 bytes）；備份 *.bak-20261218-gluetaper 可還原。
- 部署：deploy True、subdomain True，線上首頁 HTTP 200、62,832 bytes 與本機 index.html 逐字相同，/health ok。未在 Beam Studio 實機匯入驗證，請 owner 強制重新整理後重新下載確認黏貼邊尾部斜切。

## 2026-12-18 BLEED 重疊聯集去重疊＋小面板自動縮出血（owner：做小一點 BLEED 有重覆，要解決）
- 根源量化：插舌盒防塵翼與上蓋凹口間隙約 3mm，兩邊各擴 3mm 出血必相撞，任何尺寸 naive offset 都有 2 處自交（42×42×21、80×40×120 皆然）；小枕頭盒（20×20×10 以下）弧形 offset 6 處自交。
- 聯集去重疊：offsetPoly 產出後 cleanOffset 反覆找自交點、切成兩環、只留面積大的外環（聯集外邊界），小環丟棄；出血線在凹口橋接不交叉、不重覆。SVG／DXF／PDF 共用，Beambox kerf offset 同樣受惠。
- 小面板自動縮出血：opts 出血上限＝最小面板（摺線距 L/W/H 最小邊）/6，下限 0.5mm；最小邊 <18mm 時 3mm 自動縮（20×20×10 最小邊 10.229mm → 出血 1.7mm；42×42×21 最小邊 21.229mm 上限 3.54mm，3mm 不縮）。bleed=實際值、bleedSet=填的值、bleedAuto 標記；資訊列明寫自動縮原因，SVG 標題欄／PDF／DXF 標 `BLEED 1.7mm(auto<3)`，出血欄位標「小面板自動縮」，不黑箱。
- 驗證（Node 實跑頁面邏輯）：兩段 script 語法 OK；42×42×21 出血 3mm 不縮、4 盒型 BLEED 自交 0（插舌 28→24 點）；20×20×10 自動縮 1.7mm、標題與資訊列註明；強制出血 3mm 測 20/15/10/8mm 小盒與 25×10×25、80×40×120，4 盒型聯集後自交全 0；出血填 10mm 自動 cap 3.54mm、填 0 不縮；DXF／PDF BLEED 正常、Beambox 生產 SVG 無文字。ALL PASS。範例 samples/paper-box-tuck-inner42x42x21-t9pt-bleedunion.svg、samples/paper-box-tuck-inner20x20x10-t9pt-bleedauto.svg；備份 *.bak-20261218-bleedunion 可還原。

## 2026-12-18 斜切圓角參數 auto 預設可調（owner 選先加斜切圓角參數）
- 新增「斜切與圓角」四欄，空白=auto、填了照填的、填 0=不斜切／尖角；小尺寸固定 mm，不跟 cm 切換。頁面即時顯示目前實際值與 auto／自填，不黑箱。
- GLUE 黏貼邊尾端斜切 %（auto 5%，尾端總共少 5%）：影響插舌盒、抽屜外套、枕頭盒主黏貼邊；上限夾 40%。
- TUCK 插舌每邊間隙 mm（auto 4mm，沿用原幾何，舌比面板每邊窄）：只影響插舌盒上下插舌。
- TUCK 插舌尾端圓角半徑 mm（auto 依舌深／舌寬算，夾 1.5–5mm；42×42×21 auto R3.6mm）：尾端兩角以二次貝茲取樣圓角，CUT／BLEED／Beambox 生產檔自動跟著。
- DUST 防塵翼每邊斜切 mm（auto 3mm，沿用原幾何，外邊每邊內縮）：只影響插舌盒防塵翼。
- 安全夾值：TUCK 間隙 ≤ L/2−2、DUST ≤ W/2−1、圓角 ≤ min（舌深，舌寬/2），極端填值不爆幾何。
- 驗證（Node 實跑頁面邏輯，owner 案例內徑 42×42×21、UCCU 9 條）：auto GLUE 5%／TUCK 間隙 4mm／圓角 R3.6mm／DUST 3mm，GLUE 尾端 20.17mm=95%；自填 10%／1mm／R2mm／6mm 全部生效，GLUE 尾端 90%；圓角版外輪廓 48 點 vs 尖角 24 點；4 盒型 auto／全 0／極端值無 NaN；下載 SVG 20,038 bytes 無 NaN、Beambox 生產 SVG 無文字。範例 samples/paper-box-tuck-inner42x42x21-t9pt-flapparams-auto.svg；備份 *.bak-20261218-flapparams 可還原。
- 部署：deploy True、subdomain True，線上首頁 HTTP 200、69,733 bytes 與本機 index.html 逐字相同，/health ok。未在 Beam Studio 實機匯入驗證，請 owner 強制重新整理，空白看 auto 實際值，再填一組自訂值看刀模跟著變。

## 2026-12-18 紙張排模 A4 直／橫（owner：規格只有幾種可以用點的，常用 A4 直橫一張排多少模）— 已部署上線 2026-12-18 19:15 owner 點頭
- 規格改點選：A4 直 210×297／A4 橫 297×210／A3 直／A3 橫／SRA3 直／SRA3 橫／自訂寬高；紙邊距預設 5mm、模間距預設 3mm 可填；不旋轉刀模保絲向，紙轉直橫絲向跟著紙轉。
- 即時顯示選定規格一張幾套（欄×列、展開外框利用率）＋全部規格比較；新增「紙張排模預覽」分頁；可下載排滿一張的生產 SVG（CUT 紅／SCORE 藍、Layer 圖層名、無文字，kerf／摺線處理沿用 Beambox 設定）。
- 排版引擎抽成 packLayout 共用 Beambox 與紙張排模，maxSets 改二分搜尋（上限 512 套）；多件盒型以完整套數計。
- 驗證（Node 實跑，owner 案例內徑 42×42×21、UCCU 9 條、邊距 5／間距 3）：單件展開 183.92×141.69mm；A4 直 2 套（1×2，利用率約 83.6%）、A4 橫 1 套、A3 直 2 套、A3 橫 4 套、SRA3 直 3 套、SRA3 橫 4 套；二分 vs 逐套暴力比對全 PASS，Beambox 最多 4 套不變；A3 橫排模 SVG 7,972 bytes 無 text、CUT／SCORE 圖層名在、寬 420mm，範例 samples/paper-box-sheet-a3landscape-inner42x42x21.svg；小盒 20×20×10 A4 直 6 套／橫 4 套；放不下顯示 0 套並擋下載；抽屜盒 A4 直 2 套完整套。
- 備份 *.bak-20261218-sheetnest 可還原。部署在背景準備階段被擋（403 read-only preparation），線上仍是舊版；等 owner 點頭後跑 deploy.py 部署並核對線上 bytes／health，再請 owner 強制重新整理實測。

- 2026-12-18 19:15 owner 同意部署，補註：目前格狀排模不是緊湊 nesting，Beam Studio 裡有排模、緊湊先不做。deploy True、subdomain True，線上 200、75,169 bytes 與本機逐字相同，/health ok。等 owner 強制重新整理點 A4 直／橫實測。

## 2026-12-18 郵寄盒 Mailer 取代抽屜盒（owner：抽屜盒不用，Templatemaker mailer 這個也要做）
- 抽屜盒選項與 sleeve 外套幾何移除，盒型改為插舌盒／郵寄盒 Mailer／天地蓋盒／枕頭盒。
- Mailer 照 Templatemaker mailer 厚信封式結構（https://www.templatemaker.nl/fr/mailer/）：裝卡片、種子包、照片等扁平但有厚度的東西，蓋片蓋下用膠帶封口。參數對應：長寬高 L/W/H、重疊 overlap、拇指孔寬 thumb hole、材料厚度（紙厚條數）、蓋片高度（overlap）、蓋片角度 flap angle、圓角（TUCK 圓角參數共用）。
- 一件式淨：蓋片（梯形、角度可調、圓角）→上蓋（左右防塵翼）→後牆→底（左右側牆）→前牆（拇指孔半圓缺口）；角落 4 片黏耳 GLUE 剖面，尾端斜切沿用 GLUE 參數。L=袋口長、W=袋身深、H=厚度（牆高）。
- 新增參數欄（空白=auto）：MAILER 蓋片重疊 overlap mm（auto 依厚度夾 12–35）、拇指孔寬 mm（auto 20，0=無）、蓋片角度 °（auto 80，90=直邊）。
- 驗證（Node）：4 盒型 × 5 尺寸外輪廓自交 0、無 NaN；mailer 內徑 210×148×15、UCCU 9 條展開約 240.46×339.96mm（摺線距），auto overlap 13.5mm／thumb 20mm／angle 80°，自填 25/0/90 生效；CAD SVG 20,855 bytes 中英文 MAILER／COVER FLAP／THUMB HOLE 在、無抽屜字樣，DXF/PDF 產出正常，Beambox 生產 SVG 無文字；範例 samples/paper-box-mailer-inner210x148x15-t9pt.svg。備份 *.bak-20261218-mailer 可還原。
- 未驗證：未實機試摺／Beam Studio 匯入；A4 直放不下 210×148 郵寄盒 1 套（展開高約 340mm），排模會顯示 0 套擋下載，屬正確行為，要換 A3 或縮小。
- 部署：deploy True、subdomain True，線上首頁 200、78,855 bytes 與本機逐字相同、郵寄盒字樣在線、抽屜按鈕不在，/health ok。GitHub MIT 開源同步 https://github.com/ipapermuse/paper-box-dieline（index/README 更新、mailer 範例新增，遠端 index 與本機逐字相同驗證）。

## 2026-12-18 信封 Envelope 新增（owner：Templatemaker envelope 這個要做）
- 新增第 5 種盒型「信封 Envelope」（https://www.templatemaker.nl/fr/envelope/）：只填 W 信封寬 × H 信封高（L 不使用，欄位標籤自動切換），C6 常用尺寸按鈕 W162×H114（點了自動切信封＋外徑）。
- 參數（空白=auto）：ENVELOPE 重疊 overlap mm（auto 依 H 夾 10–30；封口蓋深=底蓋深=(H+overlap)/2，摺下重疊量=overlap）、圓角半徑 corner radius mm（auto 5，0=尖角，蓋片外角圓角）、省紙斜放開關（預設自動）。
- 一件式菱形展開：正面本體四邊摺線、左右側翼（GLUE 黏貼剖面，底蓋蓋上黏住）、底蓋、封口蓋梯形尖端；側翼／底蓋強斜切，展開外框斜放時縮小。
- 省紙斜放：CAD 刀模圖正放看圖；紙張排模／Beambox 生產排版自動試 0–90°（2.5° 步進）選排最多套角度（同套數選外框面積小），資訊列顯示斜放角度，排模 SVG 註解 diagDeg。Templatemaker 說明模板斜放省紙、A6 信封可從 A4 做出。
- 驗證（Node）：兩段 script 語法 OK；C6 W162×H114、UCCU 9 條 auto overlap 20.52mm／圓角 R5，展開 220.32×248.52mm；overlap 自填 30 展開高 258mm=2H+overlap；5 盒型皆可產生、無 NaN；A4 直邊距 5／間距 3 斜放 40° 外框 198.98×220.98mm 排 1 套（正放 0 套，斜放才進 A4），斜放座標全在可用區內；Beambox 斜放 47.5° 排 1 套。CAD SVG 17,074 bytes 中英文 ENVELOPE／SEAL FLAP 在、無 NaN；A4 斜放排模 SVG diagDeg=40。範例 samples/paper-box-envelope-c6-w162xh114-t9pt.svg、samples/paper-box-envelope-c6-a4-diagonal.svg。備份 *.bak-20261218-envelope 可還原。
- 未驗證：未實機試摺／Beam Studio 匯入；斜放後絲向跟著轉 40°，紙紋方向請 owner 確認可接受。

## 2026-12-18 信封幾何對照 Templatemaker 修正（owner 給 envelope 210×148 SVG：你看你的）
- 對照檔案：Templatemaker envelope W=210、H=148、OVERLAP=12.5、R=7、MARGIN=25，展開斜放 -atan(H/W)≈-35.2°。逐點旋轉還原比對：中央面板 210×148、肩部直邊 12.5、翼尖圓弧 R7。
- 舊版差異：側翼深只有 0.18W（210 時 37.8mm）、上下翼深 (H+overlap)/2、overlap auto 依 H、圓角 auto R5 且多角都倒、側翼 GLUE 剖面——不是經典菱形信封，左右翼摺入不到中央。
- 修正一致：中央 W×H、左右三角翼深 W/2（翼尖到中央）、上下五邊形翼深 H/2+overlap（肩部直邊長 overlap、翼尖越過中央 overlap）、overlap 預設 12.5mm、圓角預設 R7 真圓弧只倒四個翼尖、移除側翼 GLUE 剖面（底蓋摺上黏住左右翼）。正放展開外框（尖角）2W×2(H+overlap)，210×148 時 420×321mm，圓角後實際外框約 409.7×317.9mm；與 Templatemaker 檔案旋轉還原後頂點誤差約 0.1mm 內（其 SVG 72dpi 換算）。
- 影響：C6 162×114 展開變大（尖角 324×253mm），斜放外框約 265×207mm，扣邊距後 A4 排 0 套（舊版進 A4 是側翼太短的假象），A3 斜放 42.5° 排 1 套；範例改 samples/paper-box-envelope-210x148-overlap12.5-r7.svg、paper-box-envelope-c6-w162xh114-t9pt.svg、paper-box-envelope-c6-a3-diagonal.svg，舊 A4 斜放範例移除。備份 *.bak-20261218-envelope-templatemaker 可還原。
- 未驗證：未實機試摺／Beam Studio 匯入；W/H 為摺線距（外徑模式會扣紙厚），與 Templatemaker 成品尺寸定義差一個紙厚，頁面換算表有標明。

## 2026-12-18 Beam Studio SVG 匯入警告 #808 修正（owner 信封 inner6×210×148、UCCU 厚磅 25 條）
- 根源不是圖片連結：檔案無 <image>／href／xlink 外部連結。標題欄文字 `(auto<3)` 的 `<` 未跳脫，SVG 不是合法 XML，Beam Studio 誤報「不存在的圖片路徑」。
- 修正：出血自動縮標示改 `(auto&lt;3)`，顯示仍為 auto<3。備份 *.bak-20261218-xmlescape。
- 驗證（Node 重產 owner 案例）：bleed auto 1.11mm、SVG 13,706 bytes、含 auto&lt;3、無 raw auto<、無 image/href/xlink，XML 解析 OK 491.21×450.46mm；5 盒型 bleedAuto 皆無 raw auto<／image／href。範例 samples/paper-box-envelope-inner6x210x148-t25pt-fixed.svg。

## 2026-12-18 信封 L 欄禁用（owner：信封是薄的，L 可以設定成不能填）
- 選「信封 Envelope」時 L 輸入欄 disabled 灰掉（標籤「L（信封不使用，不能填）」＋title 提示），只能填 W 信封寬 × H 信封高；切回其他盒型 L 自動恢復可填。render 時 syncLabels 同步切換，常用尺寸按鈕切信封也生效。
- 驗證：script 與 worker.js node --check 通過；模擬 syncLabels 信封 L disabled=true、切回插舌 disabled=false。備份 *.bak-20261218-envLdisabled。

## 2026-12-18 插舌盒轉角梯形算紙厚（owner 對照 Templatemaker cardbox 42×42×21：轉角有算紙厚、像梯形）
- 對照檔案：Templatemaker cardbox L=42、W=42、H=21、THUMB=10、TUCK=20、GLUE=15、GLUEANGLE=80、T=0.5、R=15。逐點量測（72dpi 換算）：插舌舌寬 41（每邊內縮 = 紙厚 T=0.5）、肩部水平切口長 5mm、45° 梯形缺口深 1mm（=2T）、插舌摺線長 30mm（兩端各縮 6mm）且向蓋內移 1mm（=2T）；防塵翼一邊根部內縮 T=0.5、直邊讓位 4mm 後 45° 階梯內縮 0.5→1.5→2.5、外邊內縮 6.52mm，另一邊 45° 斜切 3mm、外邊內縮 4.58mm（梯形邊在遠離上蓋那側）。
- 舊版差異：插舌每邊間隙 auto 4mm、舌側邊斜直線、摺線全寬在蓋邊、無肩部梯形缺口；防塵翼根部全寬、兩邊對稱斜切 3mm，無紙厚讓位。
- 修正一致：TUCK 每邊間隙 auto 改 = 紙厚 t（自填仍可覆寫），舌側邊改直邊＋肩部水平；新增肩部梯形缺口內部切線（肩部長約 L×12%、45° 斜邊、深 2t，夾 0.3–2.5mm），插舌摺線兩端各縮肩部+2t 並向蓋內移 2t；DUST 防塵翼改梯形轉角（一邊根部內縮 t＋直邊讓位＋45° 階梯 t→t+1→t+2、外邊內縮斜切基準+3.52，另一邊 45° 斜切基準 auto 3mm、外邊內縮基準+1.58）。生產檔（Beambox／紙張排模）同步包含內部梯形切線（CUT，不做 kerf 偏移），舊版生產檔只輸出外輪廓會漏切。
- 驗證（Node 實跑）：面板 42×42、H21、t=0.5 時舌間隙 0.5、缺口深 1、肩部 5.04、摺線長 29.92（Templatemaker 5／1／30，差在肩部公式 L×12%）；5 盒型 × 6 組尺寸紙厚外輪廓與出血 3mm 自交全 0、無 NaN；自填間隙 4mm 仍生效；owner 案例內徑 42×42×21 UCCU 9 條 SVG 21,014 bytes、25 條（厚磅）21,182 bytes，XML 解析 OK；Beambox 生產 CUT 5 條（外輪廓＋4 梯形切口）、無文字。範例 samples/paper-box-tuck-inner42x42x21-t9pt-cardboxcorner.svg、samples/paper-box-tuck-inner42x42x21-t25pt-cardboxcorner.svg。備份 *.bak-20261218-cardboxcorner 可還原。
- 未改（非轉角範圍，明說）：Templatemaker 插舌深 20（我們 auto 18）、尾端大圓角 R15（我們 auto R3.6 可自填）、拇指孔 THUMB=10（我們無）、防塵翼深 21（我們 20）、黏貼邊角度 80°（我們尾端斜切 5%，owner 先前定版）。未實機試摺／Beam Studio 匯入驗證，請 owner 強制重新整理下載 42×42×21 厚磅版試切，看轉角梯形與摺線位置。
- 部署：deploy True、subdomain True，線上首頁 90,278 bytes 與本機 index.html 逐字相同，/health ok。GitHub MIT 開源同步 https://github.com/ipapermuse/paper-box-dieline（index/README 更新、2 個 cardboxcorner 範例新增，遠端 index 與本機逐字相同驗證）。

## 2026-12-18 尺寸預設改內徑＝商品尺寸（owner：先選單位，再選內徑或外徑，預計都改內徑即商品尺寸）
- 尺寸區順序保持：先選單位 mm／cm，再選內徑／外徑；預設仍是內徑。
- 常用尺寸（含 C6 信封）點選後改自動切到內徑，不再自動切外徑；常用尺寸標示為商品尺寸。
- 內徑文案統一標「內徑（商品尺寸）／要裝商品」：模式按鈕、說明、立體圖標題、L／W／H 欄位、換算表與資訊列同步。
- 備份 *.bak-20261218-innerproduct 可還原。依 owner 指示整理到可用再同步 GitHub，本次只部署網站、未同步 GitHub。

## 2026-12-18 專用原則：插舌盒成熟幾何＋郵寄盒尺寸映射＋天地蓋紙厚讓位（owner 定原則）
- 原則：Templatemaker 不是專給我們用，只參考其成熟幾何；本工具專給 Beambox 用，保留內徑＝商品尺寸、UCCU 紙厚條數（9條0.2286mm／厚磅25條0.635mm）、Beambox 圖層生產（CUT/SCORE，選 Layer 保留圖層名）。
- 插舌盒預設對齊成熟參數且可調：插舌深20mm、尾端真圓弧R15、拇指孔10mm、防塵翼深auto=L/2、黏貼邊角度80°（15mm黏貼邊每邊內縮2.64mm；舊尾端斜切%填了才覆寫）；轉角紙厚梯形保留（舌間隙=紙厚、肩部約L×12%、45°缺口深2t、摺線縮短內移、DUST梯形階梯）。新增參數欄：glueAngle、tuckDepth、tuckThumb、dustDepth。
- 郵寄盒尺寸映射更正：商品尺寸 L=正面寬、W=厚度/深、H=正面高，正背面L×H、厚度W。例內徑150×60×100：正背面150×100、厚度60；舊版誤把W60當袋深、H100當厚度（展開350.7×355.9、側牆100），新版9條展開270.69×355.92mm、側牆60.23mm。標籤同步：切到郵寄盒時 W=厚度/深、H=正面高，面板標背面/底牆/正面/頂牆/側牆/防塵翼。轉角紙厚梯形讓位：防塵翼/黏耳根部內縮t、側牆外角45°切t。
- 天地蓋上下盒角落黏耳與摺邊轉角紙厚梯形讓位：黏耳尾端上下各內縮max(t,牆高2.5%)成梯形，根部階梯讓位t，側牆外角45°切t，中央摺線兩端各縮t、黏耳摺線縮到尾端範圍。套合間隙：上蓋摺線距每邊+(t+1)，上蓋內徑比下盒外徑每邊大1mm（另計紙厚）。
- 驗證（Node）：兩段script語法OK；插舌內徑42×42×21厚磅展開185.54×146.91mm、自交0、Beambox最多4套；郵寄盒內徑150×60×100（9條）展開270.69×355.92mm、自交0、Beambox放得下1套；天地蓋內徑42×42×21厚磅下盒展開70.76×70.76、上蓋65.38×65.38、自交0、Beambox最多10套、套合每邊1mm。5盒型×4尺寸無NaN/自交。範例 samples/*-sample.svg（CAD六圖層＋Beambox CUT/SCORE無文字，XML解析OK）。
- 備份 *.bak-20261218-sample-tuck / *-mailer-map / *-lidbase-relief 可還原。依 owner 指示整理到可用再同步 GitHub，本次只部署網站、未同步 GitHub。未實機試切試摺，厚磅摺合鬆緊以 owner 試切為準。

## 2026-12-18 立體圖互動高亮（owner：輸入哪個欄位，上面立體圖就顯示哪個地方）
- 點／focus／輸入 L、W、H 欄位，上方立體圖即時高亮對應尺寸線、邊、面與標籤（L 紅正面寬、W 藍深／厚度、H 綠高），其他兩組淡化；輸入數字同步顯示在圖上標籤，圖下方提示列寫明現在選的是哪個位置。
- 點立體圖上的尺寸線／標籤，反向聚焦對應欄位；滑鼠 hover 欄位或圖面也會預覽高亮，但正在輸入的欄位優先，不被 hover 蓋掉；離開欄位後清除高亮。
- 信封模式：L 不能填，W 信封寬亮水平邊、H 信封高亮垂直邊，圖面不顯示 W 斜邊組。
- 驗證：兩段 script 與 worker.js 語法通過；模擬 DOM 實測 focus／輸入／hover／點圖面／blur／信封對應共 16 項 PASS。備份 *.bak-20261218-lwh-interactive 可還原。未同步 GitHub（整理到可用再同步）。

## 2026-12-18 插舌圓角回復小圓角（owner：R15太圓，一開始比較好）
- TUCK 尾端圓角預設由 R15 改回 auto 小圓角：autoR=clamp(min(舌深,舌寬)×0.18,1.5,5)mm，內徑42×42×21、厚磅、舌深20時約R3.6mm；保留真圓弧與自填參數（填0尖角、填15仍可大圓角）。
- 備份 *.bak-20261218-tuckradius-small 可還原。未同步 GitHub（整理到可用再同步）。
- 黏貼邊尾端加大：插舌 GLUE 角度預設 80°→85°（owner：最後尾巴部分可以大一點點），保留可調；15mm黏貼邊每邊內縮2.64→1.31mm，42×42×21厚磅尾端高度約16.35→19.01mm。備份 *.bak-20261218-glueangle85。

## 2026-12-18 預設紙改 UCCU Paper 厚磅（owner 明定）
- 頁面開啟預設紙厚改為 UCCU Paper 厚磅 25 條（0.635mm）：預設按鈕標「預設」並亮起，自填欄位預填 25 條／0.635mm，空白自填提示與說明同步；兩邊都空白時仍以厚磅 25 條計算。UCCU Paper 9 條（0.2286mm）仍可點選。未同步 GitHub（整理到可用再同步）。

## 2026-12-18 版面格位＋A4 拼圖拖移（owner：欄位要獨立、像拼圖一張 A4、自己能移動最好）
- 立體圖移到刀模圖下方左格，紙厚欄位在右下（預設 UCCU Paper 厚磅 25 條／0.635mm＋自填）；L/W/H 輸入互動高亮保留，點圖面反向聚焦保留。
- 主要工具獨立成編號格位方便指稱：A01 盒型、A02 單位、A03 內徑／外徑、A04 L／W／H 尺寸、A05 換算結果、A06 基本參數、A07 進階參數、A08 紙張排模、A09 下載刀模、A10 Beambox 生產、A11 注意、B01 刀模圖、B02 立體圖、B03 紙厚。L/W/H 與紙厚欄位各自獨立小格，標籤縮短不擠。
- A4 拼圖版面：一張 A4 比例格紙（12 欄格線＋A4 頁高參考線），每個工具獨立一格 tile，預設排列 B01 刀模圖右上大格、B02 立體圖與 B03 紙厚在其下方左右。桌面按住格子標題 ⠿ 拖移重排；手機用標題 ↑ ↓ 上下移動（格位直向堆疊不溢出）。排列存 localStorage（paper-box-tile-order-v1），工具列「重置預設排列」可還原。
- 驗證：3 段 script 與 worker.js 語法通過；假 DOM 實測初始預覽、紙厚預設、L/W/H 高亮、點圖聚焦、紙厚預設切換、信封 L 禁用、A01–B03 格位、預設 tile 順序、↑ 上移、localStorage 保存、重置、拖放重排共 30 項 PASS。備份 *.bak-20261218-layout-below / *-panel-grid / *-tile-board 可還原。未同步 GitHub（整理到可用再同步）。未實機瀏覽器拖放驗證，請 owner 強制重新整理後拖一格試試。

## 2026-12-18 A02/A03 緊湊格（owner：這二個欄位太大了）
- A02 單位、A03 內徑／外徑縮小緊湊：標題橫排不直排（panel-name nowrap）、說明縮短、按鈕矮一點（padding 6px、副字同行）、格 padding 減少；900px 以下格寬由 span 3 改 span 2。保留拖移與單位／內外徑功能。
- 驗證：3 段 script 與 worker.js 語法通過、worker 內 HTML 與 index.html 一致；部署 deploy True／subdomain True，線上與本機逐字相同（113,187 bytes），/health ok。備份 *.bak-20261218-a02a03-compact。未同步 GitHub（整理到可用再同步）。

## 2026-12-18 A04/B02 左右相鄰＋刀模圖兩個（owner：一個左右最大最寬、一個佔 2/3）
- A04 L/W/H 與 B02 立體圖預設左右相鄰，各佔 6/12 欄（900px 以下各 3/6 欄，手機直向堆疊）；點欄位高亮立體圖互動保留。
- 刀模圖新增第二個格位：B01 刀模圖（全寬）佔 12/12 欄、B04 刀模圖（2/3 寬）佔 8/12 欄（900px 以下 B01 6/6、B04 4/6）；B03 紙厚在 B04 右邊佔 4/12。兩圖同步同一刀模預覽與資訊列，CAD／Beambox／紙張排模分頁兩邊同步切換；B04 圖內 id 加 -b04 後綴避免重複。兩格皆可拖移／上下移動。
- 預設排列改為 A01、A02、A03、A05、A04、B02、B01、B04、B03、A06、A07、A08、A09、A10、A11；localStorage key 改 paper-box-tile-order-v2，舊排列不套用、直接用新預設。
- 驗證：3 段 script 與 worker.js 語法通過、worker 內 HTML 與 index.html 一致、靜態 id 無重複；假 DOM 實測兩預覽皆有 SVG、viewBox 相同、資訊列同步、改尺寸兩圖同步更新共 7 項 PASS。備份 *.bak-20261218-two-dieline 可還原。未同步 GitHub（整理到可用再同步）。未實機瀏覽器拖放驗證，請 owner 強制重新整理確認。

## 2026-12-18 4K 響應式拼圖 UI（owner：螢幕都是4K，CSS自己調整）
- 拼圖版面由最大1180px放寬為 `min(96vw,2400px)`；4K大螢幕自動用寬版，1080與手機仍依視窗寬自動縮小，`overflow-x:hidden` 防橫向溢出。
- 字體、標題、輸入框、按鈕、格距與內距用 `clamp` 隨視窗寬放大並設上限；A04/B02左右相鄰、B01全寬、B04佔2/3欄保留。
- 備份 *.bak-20261218-4k-ui 可還原。只部署網站，未同步 GitHub（剛同步，等 owner 再說）。
- 原則（owner 2026-12-18）：先我用得滿意，再做其他通用版本。4K 版先以 owner 實際使用滿意為準，不急著做通用版；版面與參數優先配合 Beambox 與 owner 的 4K 螢幕。

## 2026-12-18 拼圖預設版面 v3（owner：左上刀模圖，右邊和下面是能選的）
- 預設排列：B04 刀模圖（2/3，左上）、A01 盒型、A02 單位、A03 內徑／外徑、B03 紙厚、A05 換算結果（右邊 1/3 可選工具）、A04 L/W/H、B02 立體圖（左右相鄰）、B01 刀模圖（全寬）、A06 基本參數、A07 進階參數、A08 紙張排模、A09 下載刀模、A10 Beambox 生產、A11 注意。
- 右欄不再被 A06/A07 大參數擠滿；A06/A07 移到下方。localStorage key 改 paper-box-tile-order-v3 並清除 v1/v2 舊排列，拖移保留。備份 *.bak-20261218-layout-v3。只部署網站，未同步 GitHub。

## 2026-12-18 說明內折＋刀模所填即所得（owner：說明先內折，刀模圖是設計圖形要所填即所得）
- 長說明改 `<details class="note-fold">` 預設收起、點 summary 展開：頁首工具說明、A01 盒型方向、A04 立體圖說明、A07 目前實際參數值、A08 紙張排模、A09 SVG／DXF／PDF 圖層與 Beam Studio 匯入、A10 Beambox 圖層／kerf／匯入加工順序、A11 注意、B03 紙厚條數；B01/B04 資訊列保留內徑／外徑／摺線距結果可見，件別長註解收進「刀模說明」折疊。
- 所填即所得：L/W/H 與全部參數欄位綁 `input` 輸入當下即 render 重繪 B01/B04 雙刀模圖，不需按鈕、無 debounce；另補 `change` 事件作 select／spinner 保險。盒型、單位、內外徑、常用尺寸、紙厚預設、紙張規格、分頁切換原本即點擊 render。
- 驗證：3 段 script 與 worker.js 語法通過、worker 內 HTML 與 index.html 逐字相同、靜態 details 12 個且無預設 open、假 DOM 實測初始雙預覽、L/W/H 輸入即重繪、進階參數輸入即重繪、select change 重繪共 8 項 PASS。備份 *.bak-20261218-fold-notes 可還原。只部署網站，未同步 GitHub。

## 2026-12-18 刀模圖上參數拖拉＋小參數框（owner：進階參數直接在刀模圖上出現參數框或用滑鼠拉）
- B01 全寬／B04 2/3 兩張 CAD 刀模圖（插舌盒）疊上 6 個金色拖拉把手＋小參數框：插舌深（下插舌尖，上下拉）、黏貼邊寬（左右拉）、黏貼邊角度（黏貼邊尾端上下拉，拖時清舊斜切%讓角度生效）、防塵翼深（上下拉）、拇指孔（左右拉）、圓角 R（插舌尾端角斜拉）。把手位置對應實際幾何邊，旁邊虛線連到參數框。
- 拖動或在小框直接輸入，即時同步 A06 黏貼邊寬／A07 進階參數欄並 render 重繪雙圖，所填即所得；小框輸入重繪後焦點自動還原，打字不中斷。數值夾在欄位範圍（插舌深0–80、黏貼寬8–30、角度45–90、防塵翼0–120、拇指孔0–60、圓角0–30），0.5mm 步進、角度1°。
- 把手與參數框只在預覽（buildSVG forFile=false 的 paramOverlay），下載 SVG／DXF／PDF 與 Beambox 生產檔不含 foreignObject／把手。其他盒型（郵寄／天地蓋／枕頭／信封）暫無圖上把手，仍用 A07 欄位。
- 驗證：3 段 script 與 worker.js 語法通過、worker 內 HTML 與 index.html 逐字相同；假 DOM 實測 22 項 PASS（雙圖各6把手6參數框、預設值20/15/85、拖插舌深→30、拖黏貼寬→20、拖角度→80且清 glueTaper、小框輸入防塵翼40同步欄位並還原焦點、拖拇指孔→16、下載 SVG 無把手）。備份 *.bak-20261218-param-drag 可還原。只部署網站，未同步 GitHub。未實機瀏覽器拖拉驗證，請 owner 強制重新整理後在 B04 圖上拉金色圓點試試。

## 2026-12-18 工作流程步驟標示（owner：1填商品長寬高，2圖形出來後再進階調整）
- 界面步驟標清楚：工具列改「工作流程」①第一步商品尺寸（填要裝商品長／寬／高，A04，刀模圖即時出來）→②第二步圖上進階調整（B04／B01 圖上拖金色圓點，調 R 角、黏貼邊多一點／少一點、防塵翼多一點／少一點）。
- A04 標「① 第一步」商品尺寸、B02 立體圖同標第一步；B04／B01 刀模圖與 A07 進階參數標「② 第二步」，A07 說明優先圖上拖、數字欄備用同步。
- 長說明維持 `<details>` 內折預設收起，不佔版面；所填即所得與圖上拖拉功能不變。
- 備份 *.bak-20261218-workflow-steps 可還原。只部署網站，未同步 GitHub。

## 2026-12-18 物理防呆（owner：防塵翼兩邊加起來要小於正面，符合物理）
- 間隙 gap=max(1mm, 2×紙厚)。防塵翼深上限=正面寬 L/2−gap（兩邊摺下加起來 < L），auto 也改 L/2−gap。
- 插舌深上限=盒高 H−gap；黏貼邊寬上限=min(30, 側面 W−gap)；黏貼角度下限依尾端不能斜到消失動態計算。
- 拇指孔上限=min(60, L−2gap, 0.9H)；圓角 R 上限=min(舌深, 舌寬/2)；插舌間隙/防塵翼斜切維持既有上限。
- 拖拉把手、圖上小參數框、A07 欄位輸入都自動夾到上限，A07 顯示物理上限與「已夾到上限」提示，欄位 max 屬性同步。
- 備份 *.bak-20261218-physical-guards 可還原。只部署網站，未同步 GitHub。

## 2026-12-18 紙厚連動全面審核（owner：紙厚度尺寸連動最重要）
- 連動鏈：紙厚 t → 內/外徑與摺線距（摺線距=內徑+t、外徑=內徑+2t）→ 幾何全部以摺線距計算 → 梯形讓位（插舌間隙=t、缺口深=2t、防塵翼根部/階梯/外邊隨 t、天地蓋/郵寄盒轉角 relief=t、上蓋套合 c=t+1）→ 物理防呆間隙 gap=max(1,2t) → 排模/Beambox 以生成外框 bbox 排版，改紙厚即時 render 重算（tPt/tMm input 事件）。
- 修漏連動：防塵翼階梯步距與外邊內縮改隨 t（T=0.5 校準值不變）；郵寄盒 overlap 另加 2t 包側牆紙厚；信封 overlap 另加 2t、翼尖圓角 +t、摺線角落縮 t；枕頭盒黏貼邊改走物理防呆 glueWidth、弧深 +t（原直接用未夾的 glue）。
- 9條(0.2286) vs 25條(0.635) 內徑42×42×21 外框：插舌183.92×145.69→185.54×146.91、郵寄126.69×162.37→127.91×164.81、天地蓋69.83+63.79→70.76+65.38、枕頭99.46×37.74→100.27×38.75、信封71.34×66.65→72.07×68.95。郵寄150×60×100：270.69×356.37→271.90×358.81；信封C6：313.80×251.15→314.03×253.39。
- 備份 *.bak-20261218-thickness-linkage。未同步 GitHub。

## 2026-12-18 12欄拼圖滑鼠縮放
- 每格右邊／右下角拖拉調整欄寬，吸附 1–12 欄，標題顯示目前佔幾欄（x/12欄）；雙擊右邊填滿 12 欄，再雙擊還原；方向鍵也可調。
- B01／B04／A04／B02 與所有工具格皆可調；排列與欄寬一起存 localStorage（paper-box-tile-layout-v4，舊 v3 順序自動沿用），重置預設排列同時還原欄寬。
- 900px 以下 6 欄版面自動換算顯示，640px 以下單欄堆疊隱藏把手；欄寬設定本身仍以 12 欄保存。

## 2026-12-18 面板標籤縮小依面板縮放（owner：防塵翼字太大了）
- 刀模圖面板標籤（防塵翼／插舌／正面／側面／上蓋／下蓋／黏貼邊等）預設字級縮小約三成：主標籤 7→最高4.6mm、防塵翼 4.5→3.06mm、插舌 5→3.4mm。
- 新增 labelFitSize：依每個面板實際寬/高夾字級，文字寬估算 CJK=1em、ASCII=0.55em，標籤寬不超過面板寬72%、字高不超過面板高22%；小面板自動再縮小，不超出面板。五種盒型（插舌／郵寄／天地蓋／枕頭／信封）標籤都套用。
- 驗證：3段script與worker.js語法通過；Node案例插舌150×60×100與42×42×21厚磅防塵翼3.06mm、正面4.6mm、插舌3.4mm；小盒20×15×12防塵翼1.99mm、正面2.75mm。備份 *.bak-20261218-label-fit。只部署網站，未同步GitHub。

## 2026-12-18 連動尺寸亮紅顯示＋參數框填數字（owner：調整插舌深時右邊尺寸跟著顯示，亮亮的紅，含刀模總尺寸；27.8 也想用填數字）
- B01 全寬／B04 2/3 兩張刀模圖右邊常駐亮紅連動尺寸框（手機改圖下方）：拖拉金色把手、圖上小參數框輸入、A04/A06/A07 欄位輸入或 focus、紙厚、盒型/單位/內外徑切換時，即時顯示正在調整的參數實際值、受影響面板/摺線尺寸（例插舌深→上/下插舌、插舌寬、R；防塵翼深→每邊/兩邊合計/中間剩下；紙厚→缺口深/防呆間隙）、刀模展開總尺寸（多件逐件）、內徑（商品尺寸）、摺線距、外徑、紙厚條數。停止調整後亮光保留 5 秒，紅字框本身常駐不消失；正在調整的把手與參數框同步變亮紅。
- 圖上參數框放大加粗、清楚可點選：點進來自動全選（例 27.8 直接打新數字蓋掉），輸入當下即時連動，按 Enter 也套用並重新全選；小數保留 0.1mm 精度（27.8 不會被四捨五入成 28），A07 插舌深欄 step 同步 0.1。右側紅字尺寸與 B01/B04 雙圖同步更新。
- 驗證：3 段 script 語法通過；假 DOM 實測初始總尺寸 437.5×261.9、插舌深 27.8 精確保留且紅字顯示 27.8、改 30 總高 261.9→281.9、改 10 總高 248.7、雙圖紅字同步、把手/參數框 active 紅、防塵翼兩邊合計、紙厚 9 條連動共 12 項 PASS。備份 *.bak-20261218-linked-dims-red。只部署網站，未同步 GitHub。未實機瀏覽器拖拉/輸入驗證，請 owner 強制重新整理後拖插舌深、點參數框打 27.8 按 Enter 試試。

## 2026-12-18 線段旁亮紅尺寸（owner：顯示在這個地方，所看到就是所修改的）
- 調整參數時亮紅尺寸直接顯示在刀模圖對應線段旁，不只在右側紅框：插舌深紅色垂直尺寸線貼下插舌右邊段（截圖 21 那段）、防塵翼深貼防塵翼段左邊、黏貼邊寬橫跨黏貼邊段、黏貼角度在黏貼邊尾端斜切段、拇指孔在孔徑段下、圓角 R 在插舌尾端角段；每段有延伸線＋箭頭，紅色數字框壓在尺寸線中點旁，可點選輸入（全選、Enter/輸入即時連動、0.1mm 精度），金色把手移到尺寸線端點，拖拉與填數字改的都是眼前那一段。
- 總尺寸在外框：每件展開外框上邊亮紅「總寬」、左邊亮紅「總高」尺寸線（多件逐件，如天地蓋上下盒各一組）；改參數即時更新（例插舌深 20→21，總高 261.9→263.9mm）。
- 右側亮紅連動尺寸框保留作輔助（連動明細、內/外徑、紙厚）；正在調整的線段尺寸線變粗發光、數字框同步亮紅。
- 紅色線段尺寸只在 B01/B04 CAD 預覽，下載 SVG/DXF/PDF 與 Beambox 生產檔不含。其他盒型先有外框總寬/總高，線段參數仍用 A07 欄位。
- 驗證：3 段 script 與 worker.js 語法通過、worker 內 HTML 與 index.html 逐字相同；假 DOM 實測 11 項 PASS（6 條 seg-dim 線、6 個線段數字框、總寬437.5/總高261.9、雙圖同步、右側紅框保留、插舌深21顯示在段旁且總高更新263.9、下載 SVG 無覆蓋層）。備份 *.bak-20261218-seg-dim-red。只部署網站，未同步 GitHub。未實機瀏覽器拖拉/輸入驗證，請 owner 強制重新整理後看插舌段紅色尺寸。

## 2026-12-18 移除右側亮紅尺寸圖框（owner：這個圖不用）
- owner 明說紅色連動尺寸圖框不用：尺寸是顯示在刀模圖 CAD 標尺寸的地方，改也是在改的地方。已移除 B01/B04 右側亮紅尺寸框（HTML aside、CSS、linkedDimsHTML/updateLinkedDims 更新程式），提示文字改「總尺寸在外框，改也是在改的地方」。
- 只保留刀模圖線段旁 CAD 尺寸線亮紅與可填數字（插舌深、防塵翼、黏貼邊寬/角度、拇指孔、圓角 R，金色把手拖拉），以及外框總寬/總高。
- 驗證：3 段 script 與 worker.js 語法通過、worker 內 HTML 與 index.html 逐字相同；jsdom 實跑 linked-dims 0 個、seg-dim 24 條、seg-param-box 12 個、雙圖總寬/總高都在，線段框填插舌深 21 同步 A07 且總高 263.9。備份 *.bak-20261218-no-redbox。只部署網站，未同步 GitHub。

## 2026-12-18 線段標籤改小數字框（owner：看不到了，紅色大字遮住刀模）
- 線段參數標籤移除大名稱紅框（不再顯示「插舌深」等大字 label，名稱只留 aria-label/title），只剩小數字框＋小單位；框由約 42–64×22–33 縮為 29–40×11–15（SVG 單位），字級上限 7.6→4.6，input 明定 font-size:1em 避免被全域 16px 撐大裁切。
- 數字框位置再往外推避開刀模線，總寬/總高改小字，尺寸線與把手同步變細變小；右側紅框已移除不回來。
- 驗證：jsdom 實跑 linked-dims 0、seg-param-box 12 個且 label 0 個、foreignObject 29×12.93、填插舌深 21 同步總高 263.9。備份 *.bak-20261218-small-seg-label。只部署網站，未同步 GitHub。

## 2026-12-18 圖上參數框數字被裁修復（owner：看不到無法填）
- 線段小參數框加寬 29–40 → 46–60（SVG 單位）、高 11–15 → 15–20；隱藏 number 上下箭頭（原本吃掉寬度裁掉數字），input flex 佔滿、內距歸零、單位不擠壓，數字完整顯示可點選輸入，4K 與小圖都可填。備份 *.bak-20261218-parambox-clip。只部署網站，未同步 GitHub。
- 2026-12-18 圖上參數框改 HTML overlay 固定 px（88x36、18px 字），不用 foreignObject 縮放裁切；只顯示數字不標 mm/cm，單位依 A02 換算（cm 顯示除以10、輸入乘回10），角度保留 °。Playwright Chromium 實測填 15/27.8 完整顯示，截圖 parambox-test-15.png / parambox-test-27_8.png。備份 *.bak-20261218-parambox-html-overlay。未同步 GitHub。

## 2026-12-18 外框總尺寸螢光黑（owner：有區別於紅）
- 刀模外框總寬/總高尺寸線與數字改螢光黑粗體（黑線加粗、900粗體、白描邊），參數調整線段與數字框維持亮紅，兩者一眼區分。備份 *.bak-20261218-total-black。只部署網站，未同步 GitHub。截圖 total-black-test.png。

- 2026-12-18 參數框填15只剩5修復：輸入重繪保留原框節點與游標、不全選蓋字、小數點不遺失、角度部分輸入不提前夾下限；黏貼邊寬/角度框倒轉到左外側、拇指孔框移到正面外上方、圓角框移右外側不遮標示；拖拉 pointer capture + touch-action none + 保留捲動位置，主圖不被帶動；框寬96px、padding0、置中。

- 2026-12-18 參數框內收：框縮小 72x30、全部 clamp 在 SVG 預覽框內，黏貼/角度/拇指孔/防塵翼框移至空白區不遮面板標籤與 CAD 尺寸；42 與 150 案例截圖驗證。

## 2026-12-18 發布說明（owner：自己填發布的說明；發佈休息，完成目前修改後回報）
本次修改版發布內容：
- 參數數字最多小數點一位，如 21.5；圖上參數框、CAD 分段框與參數欄同步以 0.1 精度顯示/套用（角度整數）。
- 黏貼邊拉伸方向倒轉：往外（左）拉變寬、往內（右）拉變窄，以起拖點為基準連動。
- 圖上參數框字體放大回原本清楚大小：88×36px、18px 字；CAD 分段框 76×32px、16px 字，不遮標示、不超預覽範圍。
- 防塵翼參數框移回防塵翼段旁（防塵翼外邊附近），所看到就是所修改，不再跑到下面。
- CAD 右側/下方分段尺寸做成可填數字框：下方黏貼邊寬/L/W/L/W、右側插舌段/H/蓋深段/插舌段皆可手填並連動商品尺寸與參數；右側 59.4 那段旁另有防塵翼高度框可填（填 59.4 防塵翼深同步 59.4）。
- R 角不會出現在 CAD 尺寸表，圖上圓角框標示「R 值」且可手填 R 角（填 5.55 以小數一位套用 R5.6）。
- 驗證：Chromium 實測 150×60×100 與 42×42×21，截圖 cad-editable-test.png / cad-editable-42.png；CAD 防塵翼填 59.4、CAD L 填 160.6→商品 L160、黏貼邊往左拖 15→變寬。部署網站，未同步 GitHub。備份 *.bak-20261218-cad-editable。

## 2026-12-19 CAD 工業標準尺寸顯示
- owner：尺寸顯示改回 CAD 工業標準，工業標準是基本，不然別人看不懂。
- DIM 尺寸線／箭頭／延伸線／分段標註／總尺寸／R 標示回到黑白工業標準外觀；可手填數字改為小黑框標準尺寸文字，不再紅色大框遮圖（調整中僅細暗紅邊提示）。
- 黏貼邊把手移到外側左邊，往外（左）拖變寬、往內（右）拖變窄，把手跟著滑鼠走。Chromium 實測：15→往左拖變 30（上限）、往右拖變 6.6。
- 截圖 cad-standard-test.png。未同步 GitHub。

## 2026-12-19 黏貼邊配合主圖＋面板字放大＋A09 靠近刀模圖
- owner：黏貼邊方向對了，但拉的時候主圖去配合，應該黏貼邊配合主圖；正面/側面等字太小看不清楚；確定圖後 A09 下載要在刀模圖附近。
- 預覽錨定主圖：B01/B04 預覽先預留黏貼邊物理上限寬度，畫布總寬與縮放比例固定，主面板位置/比例不動，黏貼邊只往外長/往內縮（插舌盒在左、枕頭盒在右）。下載 SVG/DXF/PDF 不預留、維持實際尺寸。拖拉改畫布絕對座標換算，把手 1:1 跟滑鼠、不回饋震盪。
- 面板標籤放大：正面/側面/背面/上蓋/下蓋/側牆等主標籤放大 1.3 倍（150 案例正面 4.6→9.1mm、42 案例 4.6→6.49mm），預覽加粗深色；防塵翼/插舌等小標籤維持縮小（防塵翼 3.06mm 不變），小面板仍依面板寬高夾住不超出。
- A09 下載刀模移到預設排列第二格，緊貼 B04 刀模圖右邊，標「③ 確定圖後」；工作流程加第三步。localStorage key 改 v5 套用新預設排列，舊 v4 只保留欄寬。
- 驗證：Chromium 2560×1440 實測 150×60×100，黏貼邊 15→往左拖到上限 30、再往右拖回，主圖正面中心位移 0px、SVG 寬與 viewBox 不變；A09 在 B04 右邊同高。截圖 glue-anchor-test.png、測試 glue-anchor-test.mjs。部署網站（線上與本機 index.html 逐字相同 155,709 bytes、/health ok），未同步 GitHub。備份 *.bak-20261219-glue-anchor。

## 2026-12-19 主圖固定＋面板標籤固定字級
- owner 截圖 B01 主圖：拉伸方向對，但主圖應該固定；背面／正面／側面字還是太小。
- B01／B04 共用同一預覽 SVG，以正面中心為錨固定主面板位置與比例；拉黏貼邊／插舌／防塵翼時翼片配合主圖，畫布寬固定。首次渲染預留插舌往上長空間（上限 45mm）。
- 正面／側面／背面／上蓋／下蓋等主面板標籤改 HTML overlay 固定螢幕字級 32px 粗體（手機 20px），不隨 SVG 縮小；下載 SVG 仍保留 TEXT 圖層中英文標籤。
- Chromium 實測 150×60×100：B04 黏貼邊 15→30、B01 30→8.2，正面／背面中心位移 0px，viewBox 不變，標籤 32px／800。截圖 panel-label-fixed-test.png，測試 panel-label-fixed-test.mjs。備份 *.bak-20261219-panel-label-fixed。未同步 GitHub。

## 2026-12-19 尺寸數字無框＋列印 A4 討論圖
- owner：不要框，CAD 規格也沒有框；尺寸好了之後會直接印成 A4 size 討論。
- B01／B04 圖上所有尺寸／參數數字（插舌深、防塵翼、黏貼邊、角度、拇指孔、R 角、CAD 分段尺寸）改無框、透明底、黑字 CAD 文字外觀，白暈斷開尺寸線；點選仍可手填，focus／調整中只有細底線（黑／暗紅），不再有框遮圖。
- A09 加「列印 A4 討論圖」按鈕：刀模圖＋CAD 尺寸標註＋標題欄一頁 A4 黑白，依圖面自動選直／橫向，標題列寫內徑／外徑、紙厚、展開尺寸與列印縮放比例（非 1:1 時明寫尺寸以圖上數字為準）；列印圖不含拖拉把手與參數框。Ctrl+P 也走同一列印版面。生產仍用 SVG／DXF／Beambox 實際 mm 檔。
- 驗證：Chromium 實測 32 個圖上數字 border 0／透明底，防塵翼手填 15.5 連動欄位；150×60×100 列印 A4 橫向縮放 43.4%、printToPDF 1 頁（MediaBox A4 橫向）；42×42×180 自動直向 59.4%、42×42×21 直向 67.4%。截圖 nobox-test.png／print-a4-test.png、PDF print-a4-test.pdf、測試 nobox-print-a4-test.mjs。備份 *.bak-20261219-nobox-print-a4。未同步 GitHub。

## 2026-12-19 防塵翼進 CAD 尺寸互動＋尺寸只顯示一次
- owner 截圖：防塵翼改了（31.7），右邊尺寸不在 CAD 規格尺寸中互動；下方尺寸 150.6/60.6 兩層重覆疊。
- 根源：右側主鏈上蓋深段 59.4（W−缺口深）只有 CAD 文字不能填，防塵翼數字浮在同一段上；預覽同時畫 CAD 文字與可填數字，上下左右鏈都疊兩層。
- 修法：右側主鏈補上蓋深段可手填（填 50 → W 連動）；防塵翼深在主鏈外側另拉一條 CAD 尺寸線（延伸線對齊翼外邊與根部摺線、箭頭夾住翼深），數字可手填，拖把手／填翼上數字／填右側 CAD 尺寸三邊即時同步，B01/B04 一致。列印 A4 與下載 SVG/DXF/PDF 的 DIM 圖層也帶這條防塵翼尺寸線。
- 尺寸只顯示一次：插舌盒預覽 CAD 文字由可手填數字取代（只留尺寸線/箭頭/延伸線），總寬/總高、下方 glue/L/W/L/W、右側分段都不再兩層疊；列印/下載仍是完整 CAD 文字。
- 驗證：Chromium 實測防塵翼填 31.7→右側 CAD 31.7、右側填 45.5→欄位與翼上 45.5、拖把手 45.5→71.7 右側同步、上蓋深段填 50→W 50.6；預覽 SVG 內 150.6/60.6 文字 0 個（只剩可填數字）；列印圖含 31.7 與 59.4。截圖 dust-cad-link-test.png／dust-cad-link-crop.png、測試 dust-cad-link-test.mjs。備份 *.bak-20261219-dust-cad-link。未同步 GitHub。

## 2026-12-19 發布說明（owner 批准同步 GitHub 與程式碼空間）
- 主圖固定：B01／B04 拉黏貼邊、插舌、防塵翼時主面板位置與比例不動，翼片配合主圖伸縮。
- 面板大字：正面／側面／背面／上蓋／下蓋固定螢幕字級大字加粗，不隨圖縮小。
- 尺寸無框：圖上尺寸數字無框、透明底，照 CAD 工業標準顯示，點選仍可手填。
- 列印 A4：A09「列印 A4 討論圖」，一頁黑白、自動直橫向、標縮放比例。
- 防塵翼 CAD 連動：防塵翼深有自己的 CAD 尺寸線，拖把手／填翼上數字／填右側 CAD 尺寸三邊同步，列印與下載也帶這條線。
- 尺寸不重覆：每個 CAD 尺寸只顯示一次，可手填數字取代原 CAD 文字，不再兩層疊。
- 本版同步 GitHub ipapermuse/paper-box-dieline（主倉庫）與程式碼空間副本。

## 2026-12-19 MAILER 全面審核重做＋天地盒照插舌盒標準
- owner：MAILER 全是錯誤的；天地盒還好，但修改方向都照插舌盒（主圖固定、面板大字、尺寸無框、CAD 連動、列印 A4）。
- MAILER 舊版錯誤：蓋片深只算 overlap、沒跨過厚度 W，蓋不到正面；背面防塵翼 W×H 與正面側牆全面重疊雙層頂住；頂牆黏耳黏死打不開；拇指孔在頂牆尾端被蓋片壓住；圖上無拖拉把手、CAD 尺寸不能手填、主圖不固定、面板字小。
- MAILER 新結構（厚信封，對照 Templatemaker mailer overlap／thumb hole／dust flap size+angle／rounded corners 只參考結構）：商品 L 正面寬×W 厚度×H 正面高；蓋片深＝W＋overlap＋2t 紙厚彎折，跨頂蓋住正面；背面兩側防塵黏貼翼（dust size×H 梯形、角度可調）與底牆黏耳貼側牆內側；側牆在正面兩側；拇指孔移正面頂邊；蓋片角度／圓角 R 可調；全部物理防呆（overlap≤H−間隙、dust≤W−間隙、thumb≤L−2間隙）與紙厚梯形讓位。
- MAILER 互動照插舌盒：主圖以正面中心錨定固定（拉蓋片正面/背面標籤位置不動）、正面/背面/蓋片 32px 大字、側牆/底牆 20px、圖上 5 把手（overlap/拇指孔/蓋片角度/防塵翼寬/R）＋12 個無框 CAD 數字可手填連動（CAD 蓋片深填 120→overlap 58.1 同步）、尺寸只顯示一次、列印 A4 一頁直向 49.6%。
- 天地盒照插舌盒標準檢查修正：主圖以下盒底中心錨定、中央/前牆/後牆/側牆大字 overlay、兩件共 12 個無框 CAD 分段尺寸可手填（牆高/L/W，填牆高 50 連動欄位）、牆高把手可拖、下盒/上蓋牆高改可填參數（auto H×0.65/H×0.45）、黏耳長夾上限 W−間隙、尺寸只顯示一次、列印 A4 一頁直向 50.8%。
- 驗證：Chromium 實測 mailer-lidbase-test.mjs（150×60×100 厚磅）：mailer 展開 271.9×359.0、蓋片深 97.1＝60.6+35.2+1.27；CAD 蓋片深 120→overlap 58.1、拖把手 overlap→63.5，正面標籤位置不變；lidbase CAD 牆高 50 連動；插舌盒回歸 17 數字框/6 把手正常。截圖 mailer-test.png／lidbase-test.png。備份 *.bak-20261219-mailer-lidbase。未同步 GitHub。

## 2026-12-19 4K 一屏工作台
- owner：薄紙盒刀模產生器界面有點太差，點個東西找個資料，不在 4K 螢幕中。
- 重整桌面版面（≥1100px）：標題列與工作流程壓成兩條窄列；左邊 B04 主刀模圖固定佔一半寬、整屏高，右邊三欄控制；A01 盒型、A09 下載（SVG／DXF／PDF／列印 A4 四鈕一列）、A04 商品尺寸、B02 立體圖、B03 紙厚、A06 基本參數、A02 單位、A03 內徑／外徑第一屏全部看完，不捲動找。A07 進階參數、A08 紙張排模、A05 換算、A10 Beambox、A11 注意在右欄下方，右欄可捲、左圖 sticky 不跟著捲走。長說明維持 details 收起。
- B01 全寬刀模圖改工具列「全寬圖 B01」切換（同一左圖位置），不再兩張圖上下佔屏；拼圖拖移把手在桌面版隱藏，localStorage key 改 v6 套用新預設。手機版維持直向堆疊。
- 驗證：Chromium 3840×2160 截圖 onescreen-4k-test.png，body 不捲動，左圖 1897×2052、A09 下載 bottom 508、常用參數 bottom ≤904、A07 進階參數整格 bottom 1938 也在一屏內；1920×1080（4K 縮放）截圖 onescreen-1080-test.png，常用參數 bottom ≤928、下載 bottom 475。B01 切換實測顯示 flex、B04 隱藏、圖上 17 個參數框正常。測試 onescreen-4k-test.mjs。備份 *.bak-20261219-4k-onescreen。未同步 GitHub。

## 2026-12-19 B03 紙厚六選項
- B03 改六個選項：1 UCCU Paper 9條/0.2286mm、2 12條/0.3048mm、3 16條/0.4064mm、4 20條/0.508mm、5 UCCU Paper厚磅25條/0.635mm預設、6自填。
- 前五預設鎖定自填欄，第六自填才可填條或mm；選/填立即render連動內外徑、摺線距、幾何梯形、防呆、排模、Beambox與下載。
- Chromium實測五預設與自填15條/0.381mm，展開尺寸與外徑同步；截圖b03-six-test.png，測試b03-six-test.mjs。備份*.bak-20261219-b03-six。未同步GitHub。

## 2026-12-19 拼圖拖移恢復＋A04/B02 上下左右排

- 4K 一屏預設保留（左 B04 半屏、右控制下載第一屏），但拼圖把手 ⠿／↑／↓ 與右邊、右下欄寬 resize 全部恢復顯示可用；移除一屏 CSS 對每格 grid-column 的 !important 固定，預設改由 DEFAULT_ORDER＋DEFAULT_SPANS 達成（B04/A01/A09 各 6 欄，A04/B02/B03/A06/A02/A03/A07/A08/A05 各 2 欄，Beambox/A11 各 3 欄）。
- 排列與欄寬存 localStorage `paper-box-tile-layout-v7`，重置預設排列回 4K 一屏。
- 工具列新增「A04/B02 左右排」（各 2 欄並排，預設）與「A04/B02 上下排」（各 4 欄、B02 緊跟 A04 下方）；兩種都可再自由拖移調欄寬，排列保存。
- Chromium 3840×2160 實測：把手 14 個、resize 15 個可見；A06 右邊拖拉 2→3 欄；A03 把手拖到 A02 前順序改變並保存；上下排 A04/B02 同 x、B02 在下方，重載後仍保存；左右排回復並排；重置回預設。截圖 puzzle-restore-test.png、puzzle-pair-vertical.png、puzzle-pair-horizontal.png。備份 *.bak-20261219-puzzle-restore。未同步 GitHub。

## 2026-12-19 12欄自由格位拼圖（同步 GitHub 給 Codex）

- 拼圖改自由格位，不是順序重排：12 欄格（格線可見），每格有明確 col/row 座標；用 ⠿ 拖到任意格位就佔那格，重疊的其他格往下擠讓位（連鎖），原來的地方留空不補位；拖曳中顯示原位空框與「放這格 N欄・第M列」指示。
- 每格右邊／右下角拖拉放大縮小 1–12 欄（吸附整欄、徽章顯示 x/12欄）；放大超過右邊界整格左移貼齊，所以每格都調得到 12 欄，雙擊填滿 12 欄、再雙擊還原；放大重疊到的格往下擠。
- 預設不是二大欄位：B04 主刀模圖佔 8 欄、右邊控制 4 欄（A01/A09/B03/A07/A08/Beambox/A11 各 4 欄，A04/B02/A06/A02/A03/A05 各 2 欄），B01 全寬圖 12 欄切換覆蓋不擠走其他格。A04/B02 左右排（各2欄）／上下排（各4欄）保留，之後仍可自由拖。
- 格位＋欄寬存 localStorage `paper-box-tile-layout-v9`（舊 v7/v8 二大欄位排列不遷移，開啟即新預設）；↑↓ 上下移格位；重置回 12 欄預設。手機維持堆疊、↑↓ 重排。
- 同批包含：Mailer 全面重做（蓋片跨厚度、防塵翼/黏耳/拇指孔修正）、天地盒照插舌盒標準、4K 一屏工作台、B03 紙厚六選項連動。
- Chromium 3840×2160 實測：預設 B04 8欄/A01 4欄；A03 拖到 A06 格位（11欄68列→9欄61列）佔位、A06 被擠到69列、A08 連鎖擠到116列、A02 不動、A03 原位中心無任何格覆蓋（留空）；重載後格位保存；A02 拖拉 2→4欄、雙擊填滿12欄（col1、寬3803px）；重置回預設。截圖 puzzle-free-slot-test.png、測試 puzzle-free-slot-test.mjs。備份 *.bak-20261219-free-slot。

## 2026-12-19 文件拆分 README／CHANGELOG／AI_NOTES（owner 轉述建議）

- README 太長拆開：README 只留目前功能與規格，逐日紀錄、決策原因與驗證證據全移 CHANGELOG.md。
- 新增 AI_NOTES.md 給 Codex／Claude 檢視：repo 與 raw 連結、固定 commit 連結組法、檔案地圖、index.html 幾何核心段落（script id=core 與各函數）、尺寸紙厚出血參數、線型圖層定義、界面決策與逐項檢視清單。
- index.html 本身未改，線上版與 repo 主程式不變。

## 2026-12-19 插舌盒防塵翼兩個確定問題修正（owner：確定問題不修 why）

- dd 很小階梯超出：dustPts 的 rv 下限 1.5mm、st 下限 0.4mm，階梯總深至少 2.3mm，防塵翼深 dd 小於 2.3mm 時階梯點超出外邊、輪廓自交；dd=0 仍產生階梯點。修法：dd<=0.01 不產生階梯點（根部即外輪廓）；階梯總深超過 dd 時 rv/st 等比縮到 dd 內；斜切深度 min(di,dd) 在外邊截斷；階梯橫向不超過外邊內縮。正常 dd（42 案例約 20mm）不觸發，外輪廓逐點不變。
- 北防塵翼根部 CUT/CREASE 重疊 t：根部讓位段（長 t）是 CUT，摺線原本畫滿整段根部，重疊段雷射先 SCORE 再 CUT 重複加工。修法：三片防塵翼根部摺線都從讓位段之後開始；dd=0 不畫根部摺線；另移除右側面下邊 xs4-xs5 一條與外輪廓整段重疊的錯誤摺線（該邊無翼）。
- 驗證 dust-fix-test.mjs 全過：42×42×21 黏貼邊 15，9 條展開 183.92×145.69mm、25 條 185.54×146.91mm 不變；150×60×100 外輪廓逐點相同、尺寸不變；dd=0/0.5/1/2/2.3/3/5 無自交、CUT/CREASE 零重疊、北翼深度不超過 dd。備份 *.bak-20261219-dust-fix。
- 未驗證：未實機雷射試切，dustPts 經驗常數 3.02/1.08 與 9 條插舌餘隙仍待廢紙試切校準。

## 2026-12-19 L形人體工學版面（owner：拆成2欄不對、預計L形、B04幾乎無法動；加入人體工學F/Z）

- 根源：B04 被 sticky＋滿屏高（100dvh）鎖住，預設又在左上，拖了幾乎不動；版面看起來是左右二大欄位。
- 改 L 形 F/Z pattern：左上 B04 主工作區 8 欄、高度 64dvh 不 sticky；右上次要控制 A01 盒型→A04 商品尺寸→B03 紙厚→A06 基本參數→A02/A03 單位內外徑；右下 A09 下載終點與 B04 下緣對齊；左下低頻 B02 立體圖/A07 進階備用/A05 換算/A08 排模/Beambox/A11 注意。
- 12 欄自由拼圖每格含 B04 可拖可 resize 1–12 欄；B04/B01 右下角拖拉同時調欄寬與圖高，圖高存 localStorage。localStorage 改 v10，舊二大欄排列不遷移，開啟即 L 形預設，重置回 L 形。
- 修 rowSpan 用 scrollHeight 高估 B04 列高造成 B04 下方大空隙，改 offsetHeight。
- Chromium 3840×2160 實測 l-layout-test.mjs：B04 col1/row1/span8 2532×1382、右上控制 col9、A09 col9 下緣 1480 與 B04 下緣 1481 對齊、B02/A07 在 B04 下方左下；拖 B04 把手 1/1→3/11 佔位擠下其他格；右下角 resize span 8→6、高 1382→1182；重置回 L 形。截圖 l-layout-test.png。備份 *.bak-20261219-l-layout。

## 2026-12-19 B04 上下高度調整（owner：B04 上下無法調整）

- 根源：高度只能抓右下角 30px 小角，且 preview-wrap 不是 flex 子項，SVG 以原始高度溢出 B04 面板，拉高低圖面不跟著縮放。
- 修法：B04/B01 整條下邊新增 24px 高 ns-resize 把手（中央雙線握把、鍵盤上下鍵可調），右下角保留同時調欄寬與高度；高度同步 B04/B01 並存 localStorage。preview-wrap 改 flex 佔滿剩餘高度，SVG height 100% 等比縮放不溢出。
- Chromium 3840×2160 實測 b04-height-test.mjs：下邊把手寬 2482px；上拉面板 1382→1062px、SVG 1141→821px；下拉面板→1302px、SVG→1061px；右下角上拉面板→1142px；重載後高度 1142px 保存。截圖 b04-height-test.png。備份 *.bak-20261219-b04-height。

## 2026-12-19 中英文切換 ZH/EN（owner：紙盒軟體增加中英文切換）

- 頁首右上新增「中文／EN」切換，主要界面文字中英互換：標題、工作流程、A01–A11／B01–B04 面板、盒型、尺寸欄位、進階參數、紙厚六選項、下載與 Beambox 按鈕、placeholder／title／aria-label，以及動態資訊列（內徑／外徑／摺線距／紙厚／出血、防呆、目前實際值）重新渲染後仍維持所選語言。
- 選擇存 localStorage `paper-box-lang`，重載保留；切回中文逐字還原原文。刀模圖 SVG 標籤維持既有中英文雙語，不受界面語言影響，下載檔不變。
- Chromium 實測 i18n-test.mjs 全 PASS：中文初始→點 EN 主要界面英文且 saved=en→改 L 動態資訊仍英文→重載仍英文→切回中文還原且 saved=zh，無頁面例外。截圖 i18n-en-test.png。備份 *.bak-20261219-i18n。
