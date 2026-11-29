<p align="center"><img src="assets/banner.svg" alt="SpatialDock Panel——把桌面擺在你身邊，正前方始終淨空。" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong></p>
<p align="center">
  <a href="https://github.com/EazyLee30/spatial-dock-panel/releases/latest"><img src="https://img.shields.io/github/v/release/EazyLee30/spatial-dock-panel?color=brightgreen&label=version" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/desktop-macOS%20%7C%20Windows-blue" alt="桌面端：macOS 與 Windows">
  <img src="https://img.shields.io/badge/glasses-Rokid%20AIUI%20%C2%B7%203DoF-blueviolet" alt="眼鏡端：Rokid AIUI，3DoF">
  <img src="https://img.shields.io/badge/locales-EN%20%C2%B7%20%E7%AE%80%20%C2%B7%20%E7%B9%81-informational" alt="英文、簡體中文、繁體中文">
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

### 下載

| 平台 | 檔案 |
| --- | --- |
| macOS 13+（Apple 晶片） | [`SpatialDock.Panel_0.2.1_aarch64.dmg`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |
| Windows 10/11（x64） | [`SpatialDock.Panel_0.2.1_x64-setup.exe`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |

**macOS：** 此版本未經 Apple 公證。第一次開啟時，在「應用程式」中按右鍵，選「打開」，再確認一次。
**Windows：** 安裝程式沒有程式碼簽章。若 SmartScreen 出現警告，選「其他資訊 → 仍要執行」。

眼鏡端應用程式「空間擴充塢」即將上架 Rokid AIUI 應用商店。

### 開始使用

1. 安裝並開啟 SpatialDock Panel。關閉視窗後它會留在選單列（macOS）或系統匣（Windows），眼鏡保持連線。
2. 在眼鏡上開啟「空間擴充塢」，畫面會顯示一組 6 位數短碼。
3. 在控制端「設定 → 配對」輸入這組短碼。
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
