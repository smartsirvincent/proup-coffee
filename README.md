# PROUP Coffee

PROUP Coffee 靜態官網，依提供的「ChatGPT版官網.html」整理，保留原版型、菜單及品牌故事。

- `index.html`：正式網站，無需安裝套件或建置。
- `images/`：Logo 與 27 張產品照，採獨立圖片檔，沒有 base64 內嵌。產品照包含首頁主視覺與 26 張菜單商品照。
- `.nojekyll`：讓 GitHub Pages 直接提供靜態檔案。

地址：新北市板橋區文化路1段313號

外送電話：[0911-978-654](tel:0911978654)

## 本機預覽

在專案根目錄執行 `python -m http.server 8000`，再開啟 <http://localhost:8000>。

## GitHub Pages

網站從 `main` 分支的根目錄部署。後續修改 `index.html` 或 `images/` 並推送至 `main`，GitHub Pages 即會重新發布。

菜單價格、蛋白質含量與商品示意照沿用來源文件；頁面保留原文件的商品資訊說明。
