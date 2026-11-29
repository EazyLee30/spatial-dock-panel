<p align="center"><img src="assets/banner.svg" alt="SpatialDock Panel — Your desk, around your head. The view ahead stays clear." width="100%"></p>

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a></p>
<p align="center">
  <a href="https://github.com/EazyLee30/spatial-dock-panel/releases/latest"><img src="assets/badges/version.svg" alt="Version 0.1.0"></a>
  <img src="assets/badges/platform.svg" alt="Desktop: macOS and Windows">
  <img src="assets/badges/glasses.svg" alt="Glasses: Rokid AIUI, 3DoF">
  <img src="assets/badges/locales.svg" alt="English, Simplified Chinese, Traditional Chinese">
  <a href="LICENSE.md"><img src="assets/badges/license.svg" alt="Freeware"></a>
</p>

# SpatialDock Panel

**Put your desk around your head, and keep the view ahead clear.**

SpatialDock Panel is the desktop companion for **SpatialDock**, a 3DoF workspace for Rokid AR glasses. Looking straight ahead you see your real monitor and nothing else. Turn your head and screens appear around it: todos, Codex, a clock with system widgets, your AI usage limits, and a Stream Deck for switching apps.

You arrange all of it here, on your Mac or PC. The glasses only draw what this panel sends them.

---

### Around you

| Where | What goes there |
| --- | --- |
| **Straight ahead** | Nothing. The centre stays transparent so you can work on your real screen. |
| **Left and right** | Any one screen each: todos, Codex, system status, a note, or a custom screen. |
| **Top: left, centre, right** | Up to three more screens. You choose the content and size of each. |
| **Below** | The Stream Deck: real app icons on rounded keys. Look down, tap the temple, and your computer switches to that app. |

Every screen is outline-only, drawn in green on black, so nothing on the glasses blocks your view.

### What you can do in the panel

- **Drag screens into place.** Screens snap to a grid and stay inside their slot. Move a screen closer and it looks bigger; move it away and it gets smaller. A head-turn boost lets a 10° turn move the view up to 20°, so you turn less.
- **Arrange the Deck.** Drag keys to reorder them, add pages, and choose real app icons or built-in ones. Changes reach the glasses as you make them.
- **Write todos.** Tap one on the glasses and it breaks into sand and drifts away; the list below moves up.
- **Send work to Codex.** Speak to the right-hand screen, then watch the task's progress and log on the glasses.
- **Watch your computer.** The status screen shows a large clock, CPU with a 30-point sparkline, memory, battery and network.
- **Weather and stocks.** Pick a city and a watchlist of up to eight symbols in Settings. The panel fetches them and the glasses draw them as Nothing-style dot-matrix widgets.
- **See your AI limits.** The built-in **AI Limits** screen shows Codex and Claude Code 5-hour and weekly usage, with a countdown to each reset.
- **Build and share screens.** Screen Studio builds custom screens from text, metrics, bars, sparklines, lists and icons, bound to local data or a JSON URL. Share one, or install screens others made from the [screen store](https://github.com/EazyLee30/spatial-dock-screens).

### Download

| Platform | File |
| --- | --- |
| macOS 13+ (Apple silicon) | [`SpatialDock Panel_0.1.0_aarch64.dmg`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |
| Windows 10/11 (x64) | [`SpatialDock Panel_0.1.0_x64-setup.exe`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |

**macOS:** this build is not notarized. The first time you open it, right-click the app in Applications, choose **Open**, then confirm.
**Windows:** the installer is not code-signed. If SmartScreen warns you, choose **More info → Run anyway**.

The glasses app, **空间扩展坞 (SpatialDock)**, is coming soon to the Rokid AIUI store.

### Getting started

1. Install and open SpatialDock Panel. It stays in the menu bar (macOS) or the system tray (Windows) when you close the window, so the glasses stay connected.
2. Open SpatialDock on your glasses. It shows a 6-digit code.
3. Enter the code under **Settings → Pairing**.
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
- **The screen store.** It loads the store index from GitHub when you open the store.
- **Custom screens with JSON URLs.** The panel fetches each URL on the screen's timer. When you install a shared screen, it lists every domain it will contact and asks first.

API keys you add to a custom screen stay on your computer and are never included when you share it.

### Feedback

Open an [issue](https://github.com/EazyLee30/spatial-dock-panel/issues) for bugs, ideas, or screens you'd like to see.

### License

SpatialDock Panel is freeware: free to download and use. See [LICENSE.md](LICENSE.md). The source code is not published.

© 2026 EazyLee30
