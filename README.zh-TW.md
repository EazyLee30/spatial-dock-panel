<p align="center"><img src="assets/banner.svg" alt="SpatialDock Panel——把桌面擺在你身邊，正前方始終淨空。" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong></p>
<p align="center">
  <a href="https://github.com/EazyLee30/spatial-dock-panel/releases/latest"><img src="assets/badges/version.svg" alt="版本 0.1.0"></a>
  <img src="assets/badges/platform.svg" alt="桌面端：macOS 與 Windows">
  <img src="assets/badges/glasses.svg" alt="眼鏡端：Rokid AIUI，3DoF">
  <img src="assets/badges/locales.svg" alt="英文、簡體中文、繁體中文">
  <a href="LICENSE.md"><img src="assets/badges/license.svg" alt="免費軟體"></a>
</p>

# SpatialDock Panel · 空間擴充塢控制端

**把桌面擺在你身邊，正前方始終淨空。**

SpatialDock Panel 是 **空間擴充塢（SpatialDock）** 的電腦端控制面板。空間擴充塢是一款執行於 Rokid AR 眼鏡上的 3DoF 工作空間：直視前方，你看到的只有真實的電腦螢幕；轉頭時，四周會出現待辦、Codex、時鐘與系統小工具、AI 額度，以及低頭可見的 Stream Deck。

這些都在電腦上用本軟體擺放。眼鏡只負責畫出控制端傳給它的內容。

---

### 你身邊的空間

| 位置 | 放什麼 |
| --- | --- |
| **正前方** | 什麼都不放，保持透明，專心看真實螢幕。 |
| **左側、右側** | 各放一塊螢幕：待辦、Codex、系統狀態、便條或自訂螢幕。 |
| **頂部 左 / 中 / 右** | 最多再放三塊，內容和大小都由你決定。 |
| **下方** | Stream Deck：圓角按鍵上是真實的應用程式圖示。低頭看著按鍵，輕點鏡腳，電腦就會切換到對應的應用程式。 |

所有螢幕只用綠色描邊、不填底色，眼鏡上不會擋住視線。

### 控制端能做什麼

- **拖曳擺放螢幕。** 螢幕依網格吸附，只在所屬槽位內移動。拉近看起來更大，推遠更小；「轉頭省力」可以讓頭轉 10°、畫面最多轉 20°，少轉頭。
- **整理 Deck。** 拖曳按鍵調整順序、新增分頁、選擇真實應用程式圖示或內建圖示，變更會即時同步到眼鏡。
- **寫待辦。** 在眼鏡上輕點一則完成，它會化作沙粒飄走，下方的項目自動上移。
- **交派工作給 Codex。** 對著右側螢幕說出任務，進度與日誌會顯示在眼鏡上。
- **看電腦狀態。** 狀態螢幕顯示大字時鐘、CPU 與 30 點迷你曲線、記憶體、電池與網速。
- **天氣與行情。** 在設定中選擇城市、加入最多 8 個自選代碼，控制端負責擷取，眼鏡以 Nothing 風格的點陣小工具顯示。
- **看 AI 額度。** 內建的「AI 額度」螢幕顯示 Codex 與 Claude Code 的 5 小時與每週用量，以及各自的重置倒數。
- **自己做螢幕、分享螢幕。** 在 Screen Studio 裡用文字、數值、進度條、曲線、清單與圖示組成螢幕，綁定本機資料或一個 JSON 網址。做好可以分享，也可以從[螢幕商店](https://github.com/EazyLee30/spatial-dock-screens)安裝別人做的螢幕。

### 下載

| 平台 | 檔案 |
| --- | --- |
| macOS 13+（Apple 晶片） | [`SpatialDock Panel_0.1.0_aarch64.dmg`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |
| Windows 10/11（x64） | [`SpatialDock Panel_0.1.0_x64-setup.exe`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |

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
- **螢幕商店：** 開啟商店時從 GitHub 讀取商店目錄。
- **使用 JSON 網址的自訂螢幕：** 依該螢幕設定的間隔擷取資料。安裝別人分享的螢幕時，會先列出它要存取的所有網域，經你同意才安裝。

你為自訂螢幕填入的 API 金鑰只存在本機，分享時不會被帶出去。

### 意見回饋

遇到問題、有新想法，或想要某種螢幕，歡迎開 [issue](https://github.com/EazyLee30/spatial-dock-panel/issues)。

### 授權

SpatialDock Panel 是免費軟體，可免費下載與使用，詳見 [LICENSE.md](LICENSE.md)。原始碼不公開。

© 2026 EazyLee30
