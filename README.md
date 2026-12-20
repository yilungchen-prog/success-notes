# 老陳的成功學筆記：新人做事基本功

網站：https://yilungchen-prog.github.io/success-notes/

老陳把自己的職場經驗整理成筆記，給剛進職場的新人。版型與運作方式沿用「老陳的原始佛學指南」。

## 核心立場（三層判準）
1. 有研究或數據支持的：只寫發現，出處放設計說明，站上不放外部連結。
2. 老陳自己親身試過的：放在「老陳的筆記」框，標明是個人經驗。
3. 流行說法、無法驗證的：標明「大家這樣說」。

不行銷、不募款。內容採 CC BY 4.0。

## 目前狀態
電子書草稿匯入完成，每章末尾有「【待補】」框，等老陳補上真實故事。回饋表單、訪客統計、每章 PDF 尚未設定。

## 結構
- index.html：版面與程式（章節切換、辭典、自動更新）
- content/：chapters.json、各章 html、glossary.json、qa.json
- version.json、sw.js：自動更新與離線快取（改內容後要同步改 index.html 的 APP_VER 與 version.json）
- tools/build_pdfs.py：產生每章 PDF（尚未使用）
