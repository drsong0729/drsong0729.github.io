# 可,行嗎？

把想做的事、想花的錢寫成公文呈上來，讓網友用紅筆批「可」「准予駁回」「再議」，再蓋上自己的職官章。

網址：https://drsong0729.github.io/doitornot/

- `index.html`：整個網站（單一檔案，不用編譯）
- `firestore.rules`：Firestore 安全規則，開頭有上線步驟和站長設定方式
- 資料庫：Firebase 專案 `ke-xing-ma`（Firestore 在 asia-east1；登入方式：匿名、Google）

改了 `firestore.rules` 之後，要到 Firebase 主控台的 Firestore →「規則」貼上並按「發布」才會生效。
