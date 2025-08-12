# 林其衞個人網站

## 網站概述
這是一個專為林其衞（有巢氏房屋宜蘭黎明國小加盟店店長）設計的專業個人網站，採用現代化的響應式設計，突出專業形象和服務特色。

## 網站特色
- 🎨 **現代化設計**：使用深鐵藍和白色配色方案，專業且美觀
- 📱 **響應式設計**：完美適配桌面、平板和手機設備
- ⚡ **快速載入**：優化的程式碼結構，確保快速載入速度
- 🎯 **SEO友好**：結構化的HTML，便於搜尋引擎優化
- 🔧 **互動功能**：平滑滾動、動畫效果、返回頂部按鈕等

## 網站結構

### 主要區塊
1. **首頁區塊** - 個人介紹和主要標語
2. **關於我** - 個人經歷、專業強項、理念等
3. **服務項目** - 透天、華廈、土地等服務
4. **成交案例** - 成功案例展示
5. **聯絡資訊** - 聯絡方式和社群連結

### 檔案結構
```
林其衞網頁/
├── index.html          # 主要HTML檔案
├── styles.css          # CSS樣式檔案
├── script.js           # JavaScript功能檔案
├── README.md           # 說明文件
└── images/             # 圖片資料夾
    ├── profile/        # 個人照片
    └── cases/          # 成交案例照片
```

## 照片放置指南

### 📁 需要創建的資料夾結構

請在網站根目錄下創建以下資料夾：

```
images/
├── profile/           # 個人形象照
└── cases/            # 成交案例照片
```

### 📸 照片放置位置說明

#### 1. 個人形象照 (`images/profile/`)
- **檔案名稱建議**：`profile-photo.jpg` 或 `profile-photo.png`
- **建議尺寸**：至少 600x800 像素
- **檔案格式**：JPG 或 PNG
- **用途**：首頁個人形象展示
- **替換方式**：將照片放入 `images/profile/` 資料夾，並在 `index.html` 中替換對應的圖片路徑

#### 2. 成交案例照片 (`images/cases/`)
- **檔案名稱建議**：
  - `case-1-toutian.jpg` (透天厝案例)
  - `case-2-huaxia.jpg` (華廈案例)
  - `case-3-land.jpg` (土地案例)
- **建議尺寸**：至少 400x300 像素
- **檔案格式**：JPG 或 PNG
- **用途**：成交案例展示區塊
- **替換方式**：將照片放入 `images/cases/` 資料夾，並在 `index.html` 中替換對應的圖片路徑



### 🔧 如何替換照片

1. **個人形象照替換**：
   ```html
   <!-- 在 index.html 中找到這段程式碼 -->
   <div class="hero-image">
       <img src="images/profile/profile-photo.jpg" alt="林其衞個人形象照" class="profile-photo">
   </div>
   ```

2. **成交案例照片替換**：
   ```html
   <!-- 在 index.html 中找到這段程式碼 -->
   <div class="case-image">
       <img src="images/cases/case-1-toutian.jpg" alt="透天厝成交案例">
   </div>
   ```



## 自訂內容

### 需要更新的內容
1. **社群連結**：在 `index.html` 中更新 Facebook、Instagram、Threads 的連結
2. **成交案例詳情**：更新案例的成交金額和時間

### 顏色自訂
如需調整顏色，請修改 `styles.css` 檔案中的 CSS 變數：
```css
:root {
    --primary-color: #1e3a8a; /* 深鐵藍 */
    --secondary-color: #3b82f6; /* 較亮的藍色 */
    --accent-color: #1d4ed8; /* 強調色 */
}
```

## 瀏覽器相容性
- Chrome (推薦)
- Firefox
- Safari
- Edge
- 支援現代瀏覽器的所有功能

## 部署建議
1. **本地測試**：直接在瀏覽器中開啟 `index.html` 檔案
2. **網頁託管**：可上傳至 GitHub Pages、Netlify、Vercel 等平台
3. **自訂網域**：建議購買專屬網域以提升專業形象

## 技術支援
如有任何問題或需要進一步的自訂，請聯絡開發團隊。

---
**網站版本**：1.0  
**最後更新**：2024年12月  
**開發者**：AI Assistant
