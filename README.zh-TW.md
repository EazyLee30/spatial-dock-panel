<p align="center"><img src="assets/banner.svg" alt="SpatialDock Panel——把桌面擺在你身邊，正前方始終淨空。" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong></p>
<p align="center">
  <a href="https://github.com/EazyLee30/spatial-dock-panel/releases/latest"><img src="https://img.shields.io/github/v/release/EazyLee30/spatial-dock-panel?color=brightgreen&label=version" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/desktop-macOS%20%7C%20Windows-blue" alt="桌面端：macOS 與 Windows">
  <img src="https://img.shields.io/badge/glasses-Rokid%20AIUI%20%C2%B7%203DoF-blueviolet" alt="眼鏡端：Rokid AIUI，3DoF">
  <img src="https://img.shields.io/badge/locales-8%20%E7%A8%AE%E8%AA%9E%E8%A8%80-informational" alt="8 種語言：簡/繁/英/日/韓/西/德/法">
  <a href="https://spatial-dock.eazylee.si/gallery"><img src="https://img.shields.io/badge/gallery-Community%20Hub-success" alt="社群分享廣場"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-Freeware-lightgrey" alt="免費軟體"></a>
</p>

# SpatialDock Panel · 空間擴充塢控制端

**把桌面擺在你身邊，正前方始終淨空。**

SpatialDock Panel 是 **空間擴充塢（SpatialDock）** 的電腦端控制面板。空間擴充塢是一款執行於 Rokid AR 眼鏡上的 3DoF 工作空間：直視前方，你看到的只有真實的電腦螢幕；轉頭時，四周會出現待辦、Codex、時鐘與系統小工具、AI 額度，以及低頭可見的 Stream Deck。

這些都在電腦上用本軟體擺放。眼鏡只負責畫出控制端傳給它的內容。

---

### 你身邊的空間

| 位置 | 放什麼 |
| --- | --- |
| **正前方** | 保持淨空透明（水平 `±20°`、俯仰 `-10° ~ +12°`），絕不遮擋你的真實電腦螢幕。 |
| **頭部周圍視野** | 在水平 `±60°` × 俯仰 `±30°` 的暫定視野內自由擺放任意數量螢幕（待辦、Codex、狀態、便條或自訂小工具），不再限制固定槽位與數量。 |
| **下方** | Stream Deck：圓角按鍵上是真實的應用程式圖示。低頭看著按鍵，輕點鏡腳，電腦就會切換到對應的應用程式。 |

所有螢幕只用綠色描邊、不填底色，眼鏡上不會擋住視線。

### 控制端能做什麼

- **自由空間畫布與定點縮放。** 在保留正前方淨空的前提下自由拖曳擺放螢幕（支援 `2° / 4° / 8°` 網格吸附）；支援捏合或拖曳四角以對角定點縮放尺寸，並提供「恢復預設佈局」與 `1.0× ~ 2.0×` 轉頭省力增益。
- **深色模式與增量 OTA 更新。** 支援跟隨系統或手動切換淺色 / 深色外觀；自動檢測並彈窗提示新版，透過差量 UI 資源 + `qbsdiff` 二進位補丁完成增量更新，無需每次重下完整安裝包。
- **整理 Deck。** 拖曳按鍵調整順序、新增分頁、選擇真實應用程式圖示或內建圖示，變更會即時同步到眼鏡。
- **寫待辦。** 在眼鏡上輕點一則完成，它會化作沙粒飄走，下方的項目自動上移。
- **交派工作給 Codex。** 對著右側螢幕說出任務，進度與日誌會顯示在眼鏡上。
- **看電腦狀態。** 狀態螢幕顯示大字時鐘、CPU 與 30 點迷你曲線、記憶體、電池與網速。
- **天氣與行情。** 在設定中選擇城市、加入最多 8 個自選代碼，控制端負責擷取，眼鏡以 Nothing 風格的點陣小工具顯示。
- **看 AI 額度。** 內建的「AI 額度」螢幕顯示 Codex 與 Claude Code 的 5 小時與每週用量，以及各自的重置倒數。
- **自己做螢幕、分享螢幕。** 在 Screen Studio 裡用文字、數值、進度條、曲線、清單與圖示組成螢幕，綁定本機資料或 JSON 網址。做好後可發佈到[社群分享廣場](https://spatial-dock.eazylee.si/gallery)或[螢幕商店](https://github.com/EazyLee30/spatial-dock-screens)，支援整套空間範本與單塊螢幕分享。

### 下載或免安裝體驗

> **不想裝軟體 / 快速驗證？** 直接開啟 **[網頁直連控制台 (spatial-dock.eazylee.si/connect)](https://spatial-dock.eazylee.si/connect)**，輸入眼鏡顯示的 6 位短碼即可透過雲端中繼即時控制眼鏡端，零安裝、無系統攔截。
>
> **官網高速直連下載（無需連至 GitHub）：** 前往 **[官網下載頁 (spatial-dock.eazylee.si/download)](https://spatial-dock.eazylee.si/download)** 自動偵測系統直接下載，附安裝說明與 SHA-256 校驗值。

| 平台 | 官網直連下載 | 說明 |
| --- | --- | --- |
| **macOS 13+（Apple Silicon 與 Intel 通用版）** | [`SpatialDock.Panel_universal.dmg`](https://spatial-dock.eazylee.si/dl/macos)（[下載頁](https://spatial-dock.eazylee.si/download#macos)） | 同時支援 M 系列與 Intel Mac；內建一鍵修復腳本 |
| **Windows 10/11（x64 安裝版）** | [`SpatialDock.Panel_x64-setup.exe`](https://spatial-dock.eazylee.si/dl/windows)（[下載頁](https://spatial-dock.eazylee.si/download#windows)） | 標準安裝精靈 |
| **Windows 10/11（x64 免安裝可攜版）** | [`SpatialDock.Panel_x64-portable.zip`](https://spatial-dock.eazylee.si/dl/windows-portable)（[下載頁](https://spatial-dock.eazylee.si/download#windows)） | 解壓後直接雙擊 `SpatialDock Panel.exe` 執行 |

*（所有版本亦同步備份於 [GitHub Releases](https://github.com/EazyLee30/spatial-dock-panel/releases/latest)。）*

**macOS 推薦一行安裝（優先透過官網邊緣節點下載，自動略過瀏覽器隔離標記）：**

```bash
curl -fsSL https://spatial-dock.eazylee.si/install.sh | sh
```

**macOS 手動下載 `.dmg` 首次開啟說明（適用 macOS 15 Sequoia 以上）：**
此免費版本未經 Apple 付費公證，且 macOS 15+ 已移除「右鍵 → 打開」。拖入「應用程式」後若提示 **「無法驗證開發者 / 已損毀，無法開啟」**，任選一種方式放行即可（僅首次需要）：
1. **系統設定放行**：點「完成」（不要移至垃圾桶）→ 開啟 **系統設定 → 隱私權與安全性** → 下滑找到 `SpatialDock Panel` 點 **「強制打開」**。
2. **終端機一行指令**：
   ```bash
   xattr -cr "/Applications/SpatialDock Panel.app" && open "/Applications/SpatialDock Panel.app"
   ```

**Windows 說明：** 安裝程式沒有程式碼簽章。若 SmartScreen 出現警告，選 **「其他資訊 → 仍要執行」**；亦可下載可攜版 `.zip` 解壓執行。

眼鏡端應用程式「空間擴充塢」即將上架 Rokid AIUI 應用商店。

### 開始使用

1. 安裝並開啟 SpatialDock Panel。關閉視窗後它會留在選單列（macOS）或系統匣（Windows），眼鏡保持連線。
2. 在眼鏡上開啟「空間擴充塢」，畫面中央會自動顯示一組 **6 位數配對短碼**。
3. 在控制端 **首頁頂部「連線 Rokid 眼鏡」卡片** 直接輸入這組短碼並按「立即配對」（亦可隨時點擊右上角 **「配對眼鏡」** 按鈕、左下角眼鏡狀態卡片、系統匣選單或按 `⇧⌘P` / `Ctrl+Shift+P`）。
4. 開啟「空間」，把螢幕拖到你想要的位置。

首次配對即可直接無線完成，無需傳輸線。配對後，同區域網路優先透過 `28420` 連接埠直連（亦支援 USB 偵錯）；跨網或經手機藍牙代理時，會自動切換雲端中繼。

### AI 額度

- **Codex** 自動可用：控制端讀取 Codex 原本就寫在電腦 `~/.codex/sessions` 中的用量資料。
- **Claude Code** 會把 5 小時與 7 天的用量交給狀態列。在「設定 → AI 額度 → 接入 Claude Code」點一次即可：控制端會先備份 `~/.claude/settings.json`，再把自己接在你現有的狀態列前面，你原本的狀態列照常顯示。按「中斷」會原樣還原。

兩者都不讀取登入憑證，也不連網。

### 隱私

控制端只在你的電腦上執行，只在你自己的網路中提供資料給眼鏡。沒有帳號，不收集統計資料。只有這幾種情況會連網：

- **無線配對與雲端中繼：** 首次 6 位數短碼配對以及無法區域網路直連時的備援通道，會經由中繼 `rokid-relay.eazylee.si` 轉發（僅在眼鏡在線時傳送資料；可透過 `SPATIALDOCK_RELAY_URL` 停用或自建）。
- **天氣與行情：** 天氣來自 Open-Meteo，行情來自騰訊財經，只在空間中放了對應螢幕時定時擷取。
- **螢幕商店與增量更新：** 開啟商店時從 GitHub 讀取目錄；開啟自動檢測或手動檢查更新時檢查 `GitHub Releases (ota-latest)` 增量清單。
- **社群分享廣場：** 僅在你主動瀏覽或上傳範本 / 螢幕時存取 [`spatial-dock.eazylee.si/gallery`](https://spatial-dock.eazylee.si/gallery)。
- **使用 JSON 網址的自訂螢幕：** 依該螢幕設定的間隔擷取資料。安裝別人分享的螢幕時，會先列出它要存取的所有網域，經你同意才安裝。

你為自訂螢幕填入的 API 金鑰只存在本機，分享時不會被帶出去。

### 使用 AI Agent 開發小工具（Codex / Claude Code 技能）

想直接讓 Codex 或 Claude Code 依規範幫你設計、驗證並上傳 `.sdscreen` 自訂螢幕到 SpatialDock Panel？安裝開源技能 **[`spatialdock-widget`](https://github.com/EazyLee30/spatial-dock-screens/tree/main/skills/spatialdock-widget)**：

```bash
# 安裝到 Codex (~/.agents/skills) 或 Claude Code (~/.claude/skills)
git clone --depth 1 https://github.com/EazyLee30/spatial-dock-screens.git /tmp/sd-screens
cp -R /tmp/sd-screens/skills/spatialdock-widget ~/.agents/skills/spatialdock-widget
cp -R /tmp/sd-screens/skills/spatialdock-widget ~/.claude/skills/spatialdock-widget
```

接著對 **Codex** 或 **Claude Code** 說：
> *「幫我製作一個顯示 GitHub PR 佇列與 CI 狀態的 SpatialDock 小工具，驗證、預覽並上傳到控制端。」*

技能內含 `.sdscreen` 契約規範（最多 64 節點、單色綠描邊準則）、離線驗證/預覽腳本 `spatialdock_widget.py`，以及直連 `http://127.0.0.1:28420` 控制端的上傳能力。歡迎分享你做好的螢幕與範本！

### 社群分享廣場 & Awesome SpatialDock

造訪 **[spatial-dock.eazylee.si/gallery](https://spatial-dock.eazylee.si/gallery)** 即可線上預覽、上傳、按讚並一鍵傳送到本機控制端，同時支援分享 **整套空間佈局範本（`.sdtemplate`）** 與 **單塊螢幕小工具（`.sdscreen`）**。

#### Awesome SpatialDock

| 名稱 | 類型 | 亮點介紹 | 連結 |
| --- | --- | --- | --- |
| **專注開發工作艙** | 整套空間範本 | 預設無遮擋淨空佈局（`±60°×±30°`）：左側待辦 + 右側 Codex + 頂部狀態 + 下方 Deck | [在 Gallery 預覽](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **極客多螢幕監控台** | 整套空間範本 | 大視野多螢幕排布：系統一覽 + 天氣曲線 + AI 額度條 + 底部 Deck 快捷矩陣 | [在 Gallery 預覽](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **極簡心流專注模式** | 整套空間範本 | 超低視覺干擾：僅保留上方輕量時鐘系統條、左側待辦前三與底部 Deck | [在 Gallery 預覽](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **`system-glance`** | 單塊螢幕 | 大字時鐘、CPU + 30 點迷你走勢圖、記憶體與上下行網速 | [查看螢幕](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/system-glance) |
| **`todo-top3`** | 單塊螢幕 | 聚焦目前最重要的前三項待辦，不佔用側邊整塊視窗 | [查看螢幕](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/todo-top3) |
| **`weather-strip`** | 單塊螢幕 | 基於 Open-Meteo 的目前溫度與未來 6 小時溫度走勢條 | [查看螢幕](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/weather-strip) |

歡迎把你的空間佈局範本或 `.sdscreen` 小工具上傳到 [spatial-dock.eazylee.si/gallery](https://spatial-dock.eazylee.si/gallery)，或在 [spatial-dock-screens](https://github.com/EazyLee30/spatial-dock-screens) 提交 PR 收錄至 Awesome 清單！

### 意見回饋與交流

遇到問題、有新想法，或想分享你的空間方案，歡迎開 [issue](https://github.com/EazyLee30/spatial-dock-panel/issues) 或前往 [社群分享廣場](https://spatial-dock.eazylee.si/gallery) 交流展示。

### 授權

SpatialDock Panel 是免費軟體，可免費下載與使用，詳見 [LICENSE.md](LICENSE.md)。原始碼不公開。

© 2026 EazyLee30
