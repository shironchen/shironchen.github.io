# shironchen.github.io

個人網站根站台。

- `/` — 個人首頁（單檔 vanilla HTML/CSS/JS，零 build）。2026-12-23 改版：村莊的貓當主角，
  配色取自村莊地圖；貓的畫法與毛色照抄 bzteam 村莊的 `drawCatBody`，村莊改配色這裡要跟著改。
- `/dark/` — 改版前的駭客終端機版（取自 commit `dc7c8cf`）
- `/resume/` — 正式履歷（繁中／简中／日本語／English），2026-05 典雅紙質改版

設計文件：`docs/superpowers/specs/`

原始私有 repo（含 PDF 與個人聯絡資料）保留於 `shironchen/resume-archive-private`。

## 標題字型

`fonts/cubic11-subset.woff2` 是俐方體 11 號（[Cubic 11](https://github.com/ACh-K/Cubic-11)）的子集，
只含 `<h1>`、`<h2>` 和站名用到的字。改標題後要重做，不然新字會變成黑體：

```bash
pip install fonttools brotli
pyftsubset Cubic_11.woff2 --text="標題用到的所有字" --flavor=woff2 --output-file=fonts/cubic11-subset.woff2
```
