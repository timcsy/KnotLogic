# Knot Logic

Louis H. Kauffman, *Knot Logic*. In *Knots and Applications*, Series on Knots and Everything, Vol. 6, ed. L. Kauffman, World Scientific, 1995, pp. 1–110.

原始論文：https://homepages.math.uic.edu/~kauffman/KnotLogic.pdf

線上閱讀：https://timcsy.github.io/KnotLogic/

## 檔案

| 檔案 | 內容 |
|---|---|
| `KnotLogic.md` | 英文全文的 Markdown 轉錄（數學式為 LaTeX） |
| `KnotLogic.zh-TW.md` | 繁體中文全文翻譯 |
| `KnotLogic.導讀.md` | 中文科普導讀 |
| `images/` | 從掃描頁裁切的 208 張圖，檔名 `pNNN-K.png` 表示第 NNN 頁的第 K 張 |
| `KnotLogic.pdf` | 原始掃描檔（128 頁） |
| `index.html` | GitHub Pages 閱讀器（marked + MathJax），可切換導讀／中文／英文 |

## 轉錄方式

原始 PDF 是沒有文字層的掃描檔。文字先以 Tesseract OCR 取得初稿，再逐頁對照掃描影像人工校對，數學式改寫為 LaTeX；圖片從 200 dpi 的原始掃描裁切。

- 每頁開頭有 `<!-- page N -->` 註解，對應 PDF 的頁碼，方便對照。
- 作者原稿中的拼字錯誤與筆誤依原樣保留，未加更正（例如 "accomodates"、`0+x = 0`）。
- 少數圖片與文字在原稿中重疊，裁切時已將混入的文字塗白，圖形本身未改動。
- 中文翻譯保留所有頁碼標記、圖片與數學式；重要術語第一次出現時附英文原文；參考文獻維持原文。

## 本機閱讀

`index.html` 以 `fetch` 載入 Markdown，直接開啟檔案會被瀏覽器阻擋，請用任一靜態伺服器，例如：

```bash
python3 -m http.server
```

然後開啟 http://localhost:8000/ 。
