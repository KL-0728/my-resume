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
- 背景：可使用深藍到紫粉的漸層光暈，搭配模糊、柔光感
- 玻璃卡片：`backdrop-filter: blur(24px);`、半透明白底、1px 半透明白邊
- hover 卡片有柔光浮起效果
- timeline：左邊垂直軸 + 圓點 + 發光
- tag 雲：膠囊狀、半透明、有對比邊框
- 保留 Apple 風格的簡潔、層次與留白

## 假資料
- 姓名：王小明
- 學校：中原大學資訊管理學系
- 目標職務：AI 工程師
- 公司類型：FinTech / 顧問業 / 科技業

## 後續流程
1. 先確認本規格檔
2. 再產出 `index.html`
3. 產出完成後可直接用 GitHub Pages 部署
