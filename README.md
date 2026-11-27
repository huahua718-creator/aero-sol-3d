# AERO SOL 3D｜晴空跨屏體感飛行系統 v1.0

整合於單一網頁的 3D 跨屏體感飛行互動系統，支援大螢幕 3D 渲染（Three.js）與手機控制器（QR Code 配對）。

## 功能特色

- **雙屏即時配對**：大螢幕自動產生 4 碼房間代碼與 QR Code，手機掃碼或開啟 `?role=controller&room=XXXX` 即可連線。
- **三種即時切換操作模式**：
  - **模式 A（動作感測器）**：陀螺儀傾斜控制、一鍵置中校正、門檻式甩動（`> 15 m/s²`）觸發渦輪翻滾、下半部盲按發射區。
  - **模式 B（MediaPipe 相機手勢）**：本地端手部 21 節點骨架辨識（`320×240`、鏡像反轉），張掌飛行、握拳連射、雙指捏合加速。
  - **模式 C（虛擬觸控與鍵盤測試）**：手機虛擬飛行搖桿，以及大螢幕單機測試面板（支援 `WASD`/方向鍵 + `Space` + `Shift`）。

## 佈署與同步說明

- 本專案為純靜態網頁（`index.html`），可直接部署至 **Vercel** 或 **GitHub Pages**（需使用 HTTPS 以支援行動裝置陀螺儀與相機權限）。
- 同瀏覽器雙分頁可透過 `BroadcastChannel` 立即離線同步測試。
- 若需**跨裝置（手機與電腦跨網）即時同步**，請於 `index.html` 中填入您自己的 Firebase 專案設定（`firebaseConfig`，並於 Firebase Console 啟用 Anonymous Auth 與 Cloud Firestore）。
