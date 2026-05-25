# Resume Portfolio Website Spec

## 目的
建立一頁式個人履歷型 Portfolio 網站，風格採 Apple Liquid Glass，適合 GitHub Pages 部署。

## 要求
- 單一 `index.html` 檔案
- CSS 內嵌在 `<style>` 中
- 不使用 React / Vue / 任何打包工具
- 手機與電腦都要好看
- 使用 Apple Liquid Glass 風格：半透明玻璃、柔光、發光、模糊背景、膠囊元素
- 頂部加一個浮動 TOC 導覽列，快速跳到每個區塊
- 優先可讀性的文字對比

## 內容區塊（順序）
1. Hero
   - 頭像
   - 名字
   - 一句話定位
   - 求職方向 pills
2. About 關於我
   - 2-3 段自介
   - 顯示求職方向 / 所在地 / 語言
3. Skills 核心技能
   - 分類成多組，tag 雲形式
4. Education 學歷
   - timeline 樣式
5. Experience 經歷
   - timeline 樣式
   - 含數字化成果
6. Awards 競賽獎項
   - 卡片 grid，含獎項 emoji badge
7. Projects 作品集
   - 卡片 grid
8. Contact 聯絡
   - 4 顆按鈕：Email / GitHub / LinkedIn / IG

## TOC 導覽列
- 包含 7 個錨點：關於 / 技能 / 學歷 / 經歷 / 獎項 / 作品 / 聯絡
- sticky 在頁面頂端
- 手機版可橫向滾動
- 點擊跳轉時 smooth scroll
- 外觀符合 Liquid Glass 膠囊狀圓角

## 設計細節
- 背景：使用兩個 `radial-gradient` 漸層光暈，從深藍過渡到紫粉，並加入慢速飄動效果，呈現柔光流動感
- 玻璃卡片：所有卡片與 section 背景須使用 `backdrop-filter: blur(24px);`，白色半透明底色，`1px` 半透明白色邊框
- hover 卡片：增加柔光浮起效果，包含向上位移、柔和陰影與亮度提升，營造 Apple 控制中心 / Big Sur 背景卡片感
- Timeline：採左側垂直軸設計，圓點需帶發光暈並置於軸上，並維持卡片本身的玻璃質感
- Tag 雲：膠囊形狀、半透明底、對比邊框、清晰文字，可與背景光暈區別開
- 文字可讀性：所有文字需保持高對比、易閱讀，避免過度透光或背景干擾
- 參考：macOS Big Sur 設定面板、iOS Control Center 玻璃質感

## 限制事項
- 只修改 `index.html` 中的 `<style>` 區塊，不重寫 HTML 結構
- 保持現有頁面內容與區塊順序不變
- 仍需符合手機與桌面響應式佈局

## 假資料
- 姓名：王小明
- 學校：中原大學資訊管理學系
- 目標職務：AI 工程師
- 公司類型：FinTech / 顧問業 / 科技業

## 後續流程
1. 先確認本規格檔
2. 再依照規格修改 `index.html` 的 `<style>` 區塊
3. 產出完成後可直接用 GitHub Pages 部署
