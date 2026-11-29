<p align="center"><img src="assets/banner.svg" alt="SpatialDock Panel——把桌面摆在你身边，正前方始终清空。" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong> · <a href="README.zh-TW.md">繁體中文</a></p>
<p align="center">
  <a href="https://github.com/EazyLee30/spatial-dock-panel/releases/latest"><img src="assets/badges/version.svg" alt="版本 0.1.0"></a>
  <img src="assets/badges/platform.svg" alt="桌面端：macOS 与 Windows">
  <img src="assets/badges/glasses.svg" alt="眼镜端：Rokid AIUI，3DoF">
  <img src="assets/badges/locales.svg" alt="英文、简体中文、繁体中文">
  <a href="LICENSE.md"><img src="assets/badges/license.svg" alt="免费软件"></a>
</p>

# SpatialDock Panel · 空间扩展坞控制端

**把桌面摆在你身边，正前方始终清空。**

SpatialDock Panel 是 **空间扩展坞（SpatialDock）** 的电脑端控制面板。空间扩展坞是一款运行在 Rokid AR 眼镜上的 3DoF 工作空间：直视前方，你看到的只有真实的电脑屏幕；转头时，四周出现待办、Codex、时钟与系统小组件、AI 额度，以及低头可见的 Stream Deck。

这些都在电脑上用本软件摆放。眼镜只负责画出控制端发给它的内容。

---

### 你身边的空间

| 位置 | 放什么 |
| --- | --- |
| **正前方** | 什么都不放，保持透明，专心看真实屏幕。 |
| **左侧、右侧** | 各放一块屏幕：待办、Codex、系统状态、便签或自定义屏幕。 |
| **顶部 左 / 中 / 右** | 最多再放三块，内容和大小都由你决定。 |
| **下方** | Stream Deck：圆角按键上是真实的应用图标。低头看着按键，单击镜腿，电脑就切到对应应用。 |

所有屏幕只用绿色描边、不填底色，眼镜上不会挡住视线。

### 控制端能做什么

- **拖动摆放屏幕。** 屏幕按网格吸附，只在所属槽位内移动。拉近看起来更大，推远更小；「转头省力」可以让头转 10°、画面最多转 20°，少扭头。
- **整理 Deck。** 拖动按键改顺序，添加分页，选择真实应用图标或内置图标，改动会实时同步到眼镜。
- **写待办。** 在眼镜上单击一条完成，它会化作沙粒飘走，下面的条目自动上移。
- **给 Codex 派活。** 对着右侧屏幕说出任务，进度和日志会显示在眼镜上。
- **看电脑状态。** 状态屏显示大号时钟、CPU 及 30 点迷你曲线、内存、电池和网速。
- **天气与行情。** 在设置里选城市、添加最多 8 个自选代码，控制端负责抓取，眼镜用 Nothing 风格的点阵小组件显示。
- **看 AI 额度。** 内置的「AI 额度」屏显示 Codex 与 Claude Code 的 5 小时和每周用量，以及各自的重置倒计时。
- **自己做屏幕、分享屏幕。** 在 Screen Studio 里用文字、数值、进度条、曲线、列表和图标搭屏幕，绑定本地数据或一个 JSON 地址。做好可以分享，也可以从[屏幕商店](https://github.com/EazyLee30/spatial-dock-screens)安装别人做的屏幕。

### 下载

| 平台 | 文件 |
| --- | --- |
| macOS 13+（Apple 芯片） | [`SpatialDock Panel_0.1.0_aarch64.dmg`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |
| Windows 10/11（x64） | [`SpatialDock Panel_0.1.0_x64-setup.exe`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |

**macOS：** 这个版本没有经过 Apple 公证。第一次打开时，在「应用程序」里右键点击，选「打开」，再确认一次。
**Windows：** 安装包没有代码签名。如果 SmartScreen 提示，选「更多信息 → 仍要运行」。

眼镜端应用「空间扩展坞」即将上架 Rokid AIUI 应用商店。

### 开始使用

1. 安装并打开 SpatialDock Panel。关闭窗口后它会留在菜单栏（macOS）或系统托盘（Windows）里，眼镜保持连接。
2. 在眼镜上打开「空间扩展坞」，屏幕上会显示一个 6 位短码。
3. 在控制端「设置 → 配对」里输入这个短码。
4. 打开「空间」，把屏幕拖到你想要的位置。

首次配对即可直接无线完成，无需数据线。配对后，同局域网优先通过 `28420` 端口直连（也支持 USB 调试）；跨网或走手机蓝牙代理时，会自动切换云端中继。

### AI 额度

- **Codex** 自动可用：控制端读取 Codex 本来就写在电脑 `~/.codex/sessions` 里的用量数据。
- **Claude Code** 会把 5 小时和 7 天的用量交给状态栏。在「设置 → AI 额度 → 接入 Claude Code」里点一次即可：控制端会先备份 `~/.claude/settings.json`，再把自己接在你现有的状态栏前面，你原来的状态栏照常显示。点「断开」会原样恢复。

两者都不读取登录凭据，也不联网。

### 隐私

控制端只在你的电脑上运行，只在你自己的网络里给眼镜提供数据。没有账号，不收集统计数据。只有这几种情况会联网：

- **无线配对与云端中继：** 首次 6 位短码配对以及无法局域网直连时的兜底通道，会经由中继 `rokid-relay.eazylee.si` 转发（仅在眼镜在线时发送数据；可通过 `SPATIALDOCK_RELAY_URL` 关闭或自建）。
- **天气与行情：** 天气来自 Open-Meteo，行情来自腾讯财经，只在空间里放了对应屏幕时定时抓取。
- **屏幕商店：** 打开商店时从 GitHub 读取商店目录。
- **用到 JSON 地址的自定义屏幕：** 按该屏幕设定的间隔去抓取。安装别人分享的屏幕时，会先列出它要访问的全部域名，征得你同意。

你为自定义屏幕填写的 API 密钥只保存在本机，分享时不会被带出去。

### 反馈

遇到问题、有新想法，或者想要某种屏幕，欢迎提 [issue](https://github.com/EazyLee30/spatial-dock-panel/issues)。

### 许可

SpatialDock Panel 是免费软件，可以免费下载和使用，详见 [LICENSE.md](LICENSE.md)。源代码不公开。

© 2026 EazyLee30
