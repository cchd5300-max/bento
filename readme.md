# 🍱 辦公室 / 團體便當飲料團購系統

專為辦公室與三班制團隊設計的點餐系統，支援便當加總、飲料甜度冰量規格選單、滷味炸物個人分袋叫餐、手機對帳找零與一鍵防跑單結單。

---

## 💡 快速啟用指南 (僅需 1 分鐘)

### 事前準備（若已有帳號可直接跳過）
1. <a href="https://github.com/signup" target="_blank">註冊 GitHub 帳號 ↗</a>
2. <a href="https://dash.cloudflare.com/sign-up" target="_blank">註冊 Cloudflare 帳號 ↗</a>
3. ⚡ **關鍵防呆小步驟（僅首次使用需要）**：
   - 登入 Cloudflare 後，先點擊左側 **Workers & Pages** ➔ 右上角 **Create** ➔ 點一下 **Connect to Git** 授權綁定您的 GitHub 帳號（綁定完成後關閉該頁即可，不需要建立專案）。
   - *(先完成此一步驟，稍後的一鍵部署才能順暢自動複製專案，避免權限同步延遲)*。

### 一鍵部署步驟
1. 完成上述準備後，點擊下方 **「Deploy to Cloudflare Workers」** 藍色按鈕：

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/jai4shao/bento)

2. 選擇您的 Cloudflare 帳號，點擊確認部署。
   - 系統將全自動複製專案、建立 D1 資料庫並配置專屬網址。
3. 部署完成後，點擊畫面顯示的網址（`https://xxx.workers.dev`）即可立即使用！
   - 首次開啟會自動完成資料庫初始化，完全不需任何指令。

---

## 🛠️ 系統功能與操作入口

- **前台登記頁面 (`/`)**：挑選姓名、瀏覽當日供餐店家菜單、支援多份點餐與規格備註；僅能修改/取消自己的點餐紀錄。
 - `payment_cards`: 多人開團收款卡片（支援 QR Code 裁切圖片、轉帳超連結、獨立卡片密碼防偽，且滿 6 天自動下架）
- **店家與菜單管理 (`/store_admin`)**：
  - **本日供餐快捷總覽**：隨時檢視與切換當班供餐店家，支援一鍵清空重選；切換為休息時自動清空該店已點餐點。
  - **三大核心分類**：
    - `便當`：正餐加總叫餐。
    - `飲料`：自動帶入固定糖量與冰量規格。
    - `合併點餐`：鹽酥雞、滷味、車輪餅等個人分裝餐點。
  - **AI 匯入助手**：提供 3 種分類專屬 Prompt，複製後讓 AI 讀取菜單圖片即可產生匯入語法。
- **訂單核銷後台 (`/admin`)**：
  - **一鍵結單鎖定**：向店家訂餐後一鍵結單，前台立即上鎖防止跑單加訂。
  - **店家分卡叫餐**：依店家各自獨立成卡，合併點餐自動轉為「個人分袋打包叫餐清單」。
  - **手機卡片對帳**：點擊人名展開點餐明細；輸入大鈔自動計算應找金額，確認找零後自動結清校正。


## 🔄 如何一鍵更新到最新版本？

本專案已內建自動同步腳本。當有新功能或介面更新時，**不會影響您原本的 D1 資料庫與店家菜單**，請依照以下步驟更新：

1. 登入您的 **GitHub**，進入當初透過一鍵部署建立的 `bento` 倉庫。
[![前往我的倉庫更新](https://img.shields.io/badge/🔄_前往我的_GitHub_倉庫執行更新-2ea44f?style=for-the-badge)](https://github.com?tab=repositories&q=bento)
2. 點擊上方選單的 **`Actions`** 分頁。
   > 💡 若是第一次使用 Actions，請先點擊畫面中的綠色按鈕 **`I understand my workflows, go ahead and enable them`** 啟用功能。
3. 在左側列表點選 **`🔄 一鍵更新便當系統 (Sync from jai4shao/bento)`**。
4. 點擊右側的 **`Run workflow`** 下拉選單，再按下綠色的 **`Run workflow`** 按鈕。
5. 等待約 15 秒出現綠色勾勾（`Success`）後，系統會自動保留您原本的 `wrangler.json` 設定檔並觸發 Cloudflare Workers 重新部署（約 1 分鐘後重新整理網頁即可看到最新版）。

---

### ⚠️ 舊版用戶首次更新補救（僅需操作一次）

如果您在 **2026/12/13 之前** 就已經完成部署，您的倉庫內尚未包含上述自動同步腳本，請先手動補上一次：

1. 打開您自己的 GitHub `bento` 倉庫，點擊右上角 **`Add file`** → **`Create new file`**。
2. 檔案名稱直接輸入：`.github/workflows/sync-bento.yml`
3. 複製 [原始專案的 sync-bento.yml 內容](https://github.com/jai4shao/bento/blob/main/.github/workflows/sync-bento.yml) 並貼上，點擊右上角 **`Commit changes...`** 存檔。
4. 完成後即可回到上方第 2 步，隨時享受一鍵更新！
