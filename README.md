# 薄紙盒刀模產生器 Paper Box Dieline Generator

給薄紙用的盒子刀模（展開圖）產生器，純前端、單一 HTML 檔，瀏覽器打開就能用。

線上試用：https://paper-box.ipaper.workers.dev/

由台中 iPaper 製作，MIT 開源，歡迎參考、修改、再散布（保留版權標示即可）。

## 功能

盒型 5 種：插舌盒、郵寄盒 Mailer（厚信封式）、天地蓋盒、枕頭盒、信封 Envelope（經典菱形：中央 W×H、左右三角翼深 W/2、上下五邊形翼深 H/2+overlap，overlap 預設 12.5mm、翼尖圓角 R7、排版自動斜放省紙）。

- 先選內徑或外徑再填 L / W / H，單位 mm / cm 可切換，附 LWH 立體圖
  - 內徑＝要裝的東西／盒內空間；外徑＝含紙最外面的尺寸
  - 外徑 = 內徑 + 2×紙厚；摺線距 = 內徑 + 紙厚 = 外徑 − 紙厚（紙中線規則）
- 紙厚用「條」（caliper point, pt / mil，1 條 = 0.0254 mm）或 mm 填，預設 UCCU Paper 9 條（0.2286 mm）、厚磅 25 條（0.635 mm），也可自填
- 黏貼邊尾端自動斜切少 5%，斜切／插舌間隙／插舌圓角／防塵翼斜切參數空白 = auto、可自填；插舌盒轉角梯形算紙厚（舌間隙 auto=紙厚、肩部 45° 缺口深 2×紙厚、摺線縮短內移、防塵翼根部內縮紙厚梯形讓位）
- 出血 bleed 真偏移，聯集去重疊，小面板自動縮出血並明寫原因
- 紙張排模：A4 / A3 / SRA3 直橫點選、自訂尺寸，算一張排幾套與利用率（格狀排模，不是緊湊 nesting）
- FLUX Beambox 40W 生產模式：工作區 400×375 mm，kerf 補償、摺線 SCORE / PERF / GUIDE

## 下載格式

- SVG：實際 mm，圖層 CUT 紅／CREASE 藍／BLEED 洋紅／GLUE 橘／DIM 綠／TEXT 灰，說明中英文雙語獨立 TEXT 圖層（雷射前關閉不加工）
  - 匯入 Beam Studio 請選「Layer（圖層）」保留圖層名稱，選「Color」會顯示色碼
- DXF：單位 mm，圖層 CUT／CREASE／BLEED／GLUE／DIM／TEXT，AutoCAD 相容
- PDF：黑白向量、實際 mm、尺寸標註、標題欄、50 mm 校正尺，列印 100% 校對
- Beambox 生產檔 SVG / DXF / PDF：只放加工線 CUT 紅／SCORE 藍，無說明文字

## 使用

直接用瀏覽器開 `index.html`，或部署到任何靜態網站／Cloudflare Workers。沒有後端、沒有追蹤、不用註冊。

生產前請先用廢紙試切，校準雷射功率／速度、kerf、焦距與紙面固定；試摺量成品內外徑再量產。紙易燃，雷射生產時人要在旁邊。

## 範例

`samples/` 內有插舌盒、郵寄盒、信封（210×148 刀模、C6 刀模＋A3 斜放排模）、A3 橫排模、Beambox 名片盒生產檔範例 SVG。

## 授權

MIT License，Copyright (c) 2026 iPaper。見 [LICENSE](LICENSE)。

---

## English

A dieline (flat pattern) generator for thin paper boxes. Single-file HTML, runs entirely in the browser.

Live demo: https://paper-box.ipaper.workers.dev/

Made by iPaper (Taichung, Taiwan), open-sourced under the MIT License.

Box types: tuck-end, mailer (thick envelope), lid-and-base, pillow box, envelope (classic diamond: W×H centre, side triangles W/2 deep, top/bottom pentagon flaps H/2+overlap, overlap 12.5mm and tip radius R7 by default, diagonal sheet placement to save paper).

- Inner or outer dimensions (L/W/H, mm/cm), caliper in points (pt/mil) or mm; in envelope mode the L field is disabled (greyed out, W×H only)
- Glue flap tail tapered 5%, adjustable flap chamfer / tuck clearance / tuck corner radius; tuck-end corners are trapezoidal with caliper compensation (tuck clearance auto = caliper, 45° shoulder notch 2× caliper deep, shortened offset crease, dust-flap root relief)
- True-offset bleed with union cleanup, auto-reduced bleed for small panels
- Sheet layout for A4 / A3 / SRA3 (portrait/landscape) with sets-per-sheet and utilization
- FLUX Beambox 40W production mode (400×375 mm), kerf compensation, score/perf/guide creases
- Downloads: layered SVG (CUT/CREASE/BLEED/GLUE/DIM/TEXT, bilingual notes), DXF (mm), PDF with dimensioning and a 50 mm check ruler

Open `index.html` in a browser or deploy it as a static site. No backend, no tracking.

Always test-cut on scrap paper and fold a sample to verify dimensions before production.

MIT License, Copyright (c) 2026 iPaper. See [LICENSE](LICENSE).
