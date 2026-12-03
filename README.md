<p align="center"><img src="assets/banner.svg" alt="SpatialDock Panel — Your desk, around your head. The view ahead stays clear." width="100%"></p>

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a></p>
<p align="center">
  <a href="https://github.com/EazyLee30/spatial-dock-panel/releases/latest"><img src="https://img.shields.io/github/v/release/EazyLee30/spatial-dock-panel?color=brightgreen&label=version" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/desktop-macOS%20%7C%20Windows-blue" alt="Desktop: macOS and Windows">
  <img src="https://img.shields.io/badge/glasses-Rokid%20AIUI%20%C2%B7%203DoF-blueviolet" alt="Glasses: Rokid AIUI, 3DoF">
  <img src="https://img.shields.io/badge/locales-8%20Languages-informational" alt="8 Languages: EN, 简, 繁, JA, KO, ES, DE, FR">
  <a href="https://spatial-dock.eazylee.si/gallery"><img src="https://img.shields.io/badge/gallery-Community%20Hub-success" alt="Community Gallery"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-Freeware-lightgrey" alt="Freeware"></a>
</p>

# SpatialDock Panel

**Put your desk around your head, and keep the view ahead clear.**

SpatialDock Panel is the desktop companion for **SpatialDock**, a 3DoF workspace for Rokid AR glasses. Looking straight ahead you see your real monitor and nothing else. Turn your head and screens appear around it: todos, Codex, a clock with system widgets, your AI usage limits, and a Stream Deck for switching apps.

You arrange all of it here, on your Mac or PC. The glasses only draw what this panel sends them.

---

### Around you

| Where | What goes there |
| --- | --- |
| **Straight ahead** | Nothing. The centre clear zone (`±20°` yaw, `-10° ~ +12°` pitch) stays transparent so your real screen is never blocked. |
| **Around your head** | Place any number of screens freely inside the `±60°` yaw × `±30°` pitch field of view — todos, Codex, system status, notes, or custom widgets — with no rigid slot count or position cap. |
| **Below** | The Stream Deck: real app icons on rounded keys. Look down, tap the temple, and your computer switches to that app. |

Every screen is outline-only, drawn in green on black, so nothing on the glasses blocks your view.

### What you can do in the panel

- **Free-form spatial canvas & fixed-anchor resize.** Drag screens anywhere around the unobstructed centre zone with configurable grid snap (`2° / 4° / 8°`). Grab any corner (or pinch on trackpad) to resize around the opposite anchor, reset everything cleanly with **Reset to default**, or boost head tracking (`1.0× ~ 2.0×`) so a small turn reaches far edges.
- **Dark mode & incremental OTA updates.** Follow system appearance or switch explicitly between Light and Dark mode. Automatic background checks detect updates and apply lightweight `qbsdiff` binary deltas plus differential UI assets instead of re-downloading full installers.
- **Arrange the Deck.** Drag keys to reorder them, add pages, and choose real app icons or built-in ones. Changes reach the glasses as you make them.
- **Write todos.** Tap one on the glasses and it breaks into sand and drifts away; the list below moves up.
- **Send work to Codex.** Speak to the right-hand screen, then watch the task's progress and log on the glasses.
- **Watch your computer.** The status screen shows a large clock, CPU with a 30-point sparkline, memory, battery and network.
- **Weather and stocks.** Pick a city and a watchlist of up to eight symbols in Settings. The panel fetches them and the glasses draw them as Nothing-style dot-matrix widgets.
- **See your AI limits.** The built-in **AI Limits** screen shows Codex and Claude Code 5-hour and weekly usage, with a countdown to each reset.
- **Build and share screens.** Screen Studio builds custom screens from text, metrics, bars, sparklines, lists and icons, bound to local data or a JSON URL. Share custom screens or entire workspace templates on the [Community Gallery](https://spatial-dock.eazylee.si/gallery) or via the [screen store](https://github.com/EazyLee30/spatial-dock-screens).

### Download or Try in Browser

> **No install / quick verification?** Open the **[Web Connect Console (spatial-dock.eazylee.si/connect)](https://spatial-dock.eazylee.si/connect)** in any browser, enter the 6-digit code shown on your glasses, and control SpatialDock live over the cloud relay — zero download, zero OS gatekeeper friction.
>
> **Fast direct downloads (no GitHub required):** Visit **[spatial-dock.eazylee.si/download](https://spatial-dock.eazylee.si/download)** to auto-detect your OS and download directly from our edge mirror (SHA-256 checksums & setup guides included).

| Platform | Direct Download (Fast Edge Mirror) | Notes |
| --- | --- | --- |
| **macOS 13+ (Universal: Apple Silicon & Intel)** | [`SpatialDock.Panel_universal.dmg`](https://spatial-dock.eazylee.si/dl/macos) ([Download Page](https://spatial-dock.eazylee.si/download#macos)) | Native support for both M-series and Intel Macs; includes one-click quarantine fix helper |
| **Windows 10/11 (x64 Installer)** | [`SpatialDock.Panel_x64-setup.exe`](https://spatial-dock.eazylee.si/dl/windows) ([Download Page](https://spatial-dock.eazylee.si/download#windows)) | Standard NSIS installer |
| **Windows 10/11 (x64 Portable ZIP)** | [`SpatialDock.Panel_x64-portable.zip`](https://spatial-dock.eazylee.si/dl/windows-portable) ([Download Page](https://spatial-dock.eazylee.si/download#windows)) | Unzip and run `SpatialDock Panel.exe` directly |

*(All release archives are also mirrored on [GitHub Releases](https://github.com/EazyLee30/spatial-dock-panel/releases/latest).)*

**macOS recommended one-line install (downloads via edge mirror, no browser quarantine prompt):**

```bash
curl -fsSL https://spatial-dock.eazylee.si/install.sh | sh
```

**macOS manual `.dmg` first-launch note (macOS 15 Sequoia and later):**
This freeware build is not Apple-notarized, and macOS 15+ removed the right-click → Open override. After dragging `SpatialDock Panel.app` into **Applications**, if macOS reports *"cannot be verified"* or *"is damaged"*, use either method once:
1. **System Settings (GUI):** Click **Done** (not Move to Trash), then open **System Settings → Privacy & Security**, scroll down to `SpatialDock Panel`, and click **Open Anyway**.
2. **Terminal (instant):**
   ```bash
   xattr -cr "/Applications/SpatialDock Panel.app" && open "/Applications/SpatialDock Panel.app"
   ```

**Windows:** the binaries are unsigned. If SmartScreen warns you, choose **More info → Run anyway** (or use the Portable ZIP).

The glasses app, **空间扩展坞 (SpatialDock)**, is coming soon to the Rokid AIUI store.

### Getting started

1. Install and open SpatialDock Panel. It stays in the menu bar (macOS) or the system tray (Windows) when you close the window, so the glasses stay connected.
2. Open SpatialDock on your glasses. A **6-digit pairing code** appears automatically in the center of the view.
3. Enter that 6-digit code directly in the **Connect Rokid Glasses** card at the top of the **Home** page and click **Pair Now** (or click the always-visible **Pair Glasses** button in the top toolbar, the bottom-left glasses status card, the tray menu, or press `⇧⌘P` / `Ctrl+Shift+P`).
4. Open **Space** and drag screens where you want them.

Pairing works wirelessly out of the box. After pairing, the glasses prefer a direct connection over your local network on port `28420` (or USB debugging) and automatically fall back to the cloud relay when needed.

### AI limits

- **Codex** works automatically. The panel reads the usage numbers that Codex already writes to `~/.codex/sessions` on your computer.
- **Claude Code** passes its 5-hour and 7-day usage to the status line. Choose **Settings → AI Limits → Connect Claude Code**. The panel backs up `~/.claude/settings.json`, adds itself in front of your current status line, and keeps your status line working as before. **Disconnect** restores the original.

Neither reads credentials or contacts the network.

### Privacy

The panel runs on your computer and serves your glasses on your own network. It has no account and sends no analytics. It makes network requests only for:

- **Wireless pairing & cloud relay.** First-time 6-digit code pairing and fallback connections when LAN direct isn't reachable use the relay at `rokid-relay.eazylee.si` (only while glasses are connected; disable or override via `SPATIALDOCK_RELAY_URL`).
- **Weather and stocks.** Open-Meteo for weather and Tencent Finance for quotes, on a timer, only while those screens are in your space.
- **The screen store & OTA updates.** Loads the store index from GitHub when opened, and checks `GitHub Releases (ota-latest)` for incremental app updates when enabled.
- **Community Gallery.** Only contacted if you browse or submit templates/screens at [`spatial-dock.eazylee.si/gallery`](https://spatial-dock.eazylee.si/gallery).
- **Custom screens with JSON URLs.** The panel fetches each URL on the screen's timer. When you install a shared screen, it lists every domain it will contact and asks first.

API keys you add to a custom screen stay on your computer and are never included when you share it.

### Build Widgets with Coding Agents (Skill for Codex & Claude Code)

Prefer letting your AI coding agent design, validate, and push custom `.sdscreen` HUD cards straight into your glasses? Install the open **[`spatialdock-widget`](https://github.com/EazyLee30/spatial-dock-screens/tree/main/skills/spatialdock-widget)** skill:

```bash
# Install for Codex (~/.agents/skills) or Claude Code (~/.claude/skills)
git clone --depth 1 https://github.com/EazyLee30/spatial-dock-screens.git /tmp/sd-screens
cp -R /tmp/sd-screens/skills/spatialdock-widget ~/.agents/skills/spatialdock-widget
cp -R /tmp/sd-screens/skills/spatialdock-widget ~/.claude/skills/spatialdock-widget
```

Then ask **Codex** or **Claude Code**:
> *"Build a SpatialDock widget showing my GitHub PR queue + build status, validate it, preview it, and upload it to SpatialDock Panel."*

The skill includes schema constraints (`<= 64` nodes, monochrome green tones, outline-only HUD legibility rules), `spatialdock_widget.py` for offline validation/preview, and direct `http://127.0.0.1:28420` panel upload.

### Community Gallery & Awesome SpatialDock

Visit **[spatial-dock.eazylee.si/gallery](https://spatial-dock.eazylee.si/gallery)** to browse, preview in monochrome AR HUD simulation, upload, and one-click install both **full Workspace Templates** (`.sdtemplate`) and **individual Screens** (`.sdscreen`)!

#### Awesome SpatialDock

| Item | Type | Highlights | Link |
| --- | --- | --- | --- |
| **Focus Dev Cockpit** | Workspace Template | Canonical unobstructed center (`±60°×±30°`), Todo + Codex + Deck + Status strip | [Browse in Gallery](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **Dual-HUD Maker Desk** | Workspace Template | Wide peripheral Weather + System Glance + Top Agent Limits + Compact Deck | [Browse in Gallery](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **Minimalist Deep Work** | Workspace Template | Ultra-clean single Todo wing + top Clock/CPU bar + lower App Deck | [Browse in Gallery](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **`system-glance`** | Single Screen | Live clock, CPU % + 30-pt sparkline, RAM & RX/TX counters | [View Screen](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/system-glance) |
| **`todo-top3`** | Single Screen | Focused top-3 active tasks with clean priority truncation | [View Screen](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/todo-top3) |
| **`weather-strip`** | Single Screen | Open-Meteo current temperature & 6-hour trend sparkline | [View Screen](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/weather-strip) |

Have a great spatial workspace template or custom `.sdscreen` widget? Share it directly on [spatial-dock.eazylee.si/gallery](https://spatial-dock.eazylee.si/gallery) or open a PR on [spatial-dock-screens](https://github.com/EazyLee30/spatial-dock-screens)!

### Feedback

Open an [issue](https://github.com/EazyLee30/spatial-dock-panel/issues) or share templates, ideas, and screens in the [Community Gallery](https://spatial-dock.eazylee.si/gallery).

### License

SpatialDock Panel is freeware: free to download and use. See [LICENSE.md](LICENSE.md). The source code is not published.

© 2026 EazyLee30
