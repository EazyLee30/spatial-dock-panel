<p align="center"><img src="assets/banner.svg" alt="SpatialDock Panel——把桌面摆在你身边，正前方始终清空。" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong> · <a href="README.zh-TW.md">繁體中文</a></p>
<p align="center">
  <a href="https://github.com/EazyLee30/spatial-dock-panel/releases/latest"><img src="https://img.shields.io/github/v/release/EazyLee30/spatial-dock-panel?color=brightgreen&label=version" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/desktop-macOS%20%7C%20Windows-blue" alt="桌面端：macOS 与 Windows">
  <img src="https://img.shields.io/badge/glasses-Rokid%20AIUI%20%C2%B7%203DoF-blueviolet" alt="眼镜端：Rokid AIUI，3DoF">
  <img src="https://img.shields.io/badge/locales-EN%20%C2%B7%20%E7%AE%80%20%C2%B7%20%E7%B9%81-informational" alt="英文、简体中文、繁体中文">
  <a href="https://spatial-dock.eazylee.si/gallery"><img src="https://img.shields.io/badge/gallery-Community%20Hub-success" alt="社区分享广场"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-Freeware-lightgrey" alt="免费软件"></a>
</p>

# SpatialDock Panel · 空间扩展坞控制端

**把桌面摆在你身边，正前方始终清空。**

SpatialDock Panel 是 **空间扩展坞（SpatialDock）** 的电脑端控制面板。空间扩展坞是一款运行在 Rokid AR 眼镜上的 3DoF 工作空间：直视前方，你看到的只有真实的电脑屏幕；转头时，四周出现待办、Codex、时钟与系统小组件、AI 额度，以及低头可见的 Stream Deck。

这些都在电脑上用本软件摆放。眼镜只负责画出控制端发给它的内容。

---

### 你身边的空间

| 位置 | 放什么 |
| --- | --- |
| **正前方** | 保持净空透明（水平 `±20°`、俯仰 `-10° ~ +12°`），绝不遮挡你的真实电脑屏幕。 |
| **头部周围视野** | 在水平 `±60°` × 俯仰 `±30°` 的暂定视野内自由摆放任意数量屏幕（待办、Codex、状态、便签或自定义小组件），不再限制固定槽位与数量。 |
| **下方** | Stream Deck：圆角按键上是真实的应用图标。低头看着按键，单击镜腿，电脑就切到对应应用。 |

所有屏幕只用绿色描边、不填底色，眼镜上不会挡住视线。

### 控制端能做什么

- **自由空间画布与定点缩放。** 在保留正前方净空的前提下自由拖动摆放屏幕（支持 `2° / 4° / 8°` 网格吸附）；支持直接捏合或拖拽四角以对角定点缩放物理尺寸，并提供「恢复默认布局」与 `1.0× ~ 2.0×` 转头省力增益。
- **深色模式与增量 OTA 更新。** 支持跟随系统或手动切换浅色 / 深色外观；自动检查并弹窗提示新版，通过差量 UI 资源 + `qbsdiff` 二进制补丁完成增量更新，无需每次重下完整安装包。
- **整理 Deck。** 拖动按键改顺序，添加分页，选择真实应用图标或内置图标，改动会实时同步到眼镜。
- **写待办。** 在眼镜上单击一条完成，它会化作沙粒飘走，下面的条目自动上移。
- **给 Codex 派活。** 对着右侧屏幕说出任务，进度和日志会显示在眼镜上。
- **看电脑状态。** 状态屏显示大号时钟、CPU 及 30 点迷你曲线、内存、电池和网速。
- **天气与行情。** 在设置里选城市、添加最多 8 个自选代码，控制端负责抓取，眼镜用 Nothing 风格的点阵小组件显示。
- **看 AI 额度。** 内置的「AI 额度」屏显示 Codex 与 Claude Code 的 5 小时和每周用量，以及各自的重置倒计时。
- **自己做屏幕、分享屏幕。** 在 Screen Studio 里用文字、数值、进度条、曲线、列表和图标搭屏幕，绑定本地数据或 JSON 地址。做好后可发布到[社区分享广场](https://spatial-dock.eazylee.si/gallery)或[屏幕商店](https://github.com/EazyLee30/spatial-dock-screens)，支持整套空间模版与单块屏幕分享。

### 下载

| 平台 | 文件 |
| --- | --- |
| macOS 13+（Apple 芯片） | [`SpatialDock.Panel_0.2.1_aarch64.dmg`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |
| Windows 10/11（x64） | [`SpatialDock.Panel_0.2.1_x64-setup.exe`](https://github.com/EazyLee30/spatial-dock-panel/releases/latest) |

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
- **屏幕商店与增量更新：** 打开商店时从 GitHub 读取目录；开启自动检查或手动检测更新时检查 `GitHub Releases (ota-latest)` 增量清单。
- **社区分享广场：** 仅在你主动浏览或上传模版 / 屏幕时访问 [`spatial-dock.eazylee.si/gallery`](https://spatial-dock.eazylee.si/gallery)。
- **用到 JSON 地址的自定义屏幕：** 按该屏幕设定的间隔去抓取。安装别人分享的屏幕时，会先列出它要访问的全部域名，征得你同意。

你为自定义屏幕填写的 API 密钥只保存在本机，分享时不会被带出去。

### 用 AI Agent 开发小组件（Codex / Claude Code 技能）

想直接让 Codex 或 Claude Code 按规范帮你设计、校验并上传 `.sdscreen` 自定义屏幕到 SpatialDock Panel？安装开源技能 **[`spatialdock-widget`](https://github.com/EazyLee30/spatial-dock-screens/tree/main/skills/spatialdock-widget)**：

```bash
# 安装到 Codex (~/.agents/skills) 或 Claude Code (~/.claude/skills)
git clone --depth 1 https://github.com/EazyLee30/spatial-dock-screens.git /tmp/sd-screens
cp -R /tmp/sd-screens/skills/spatialdock-widget ~/.agents/skills/spatialdock-widget
cp -R /tmp/sd-screens/skills/spatialdock-widget ~/.claude/skills/spatialdock-widget
```

之后直接对 **Codex** 或 **Claude Code** 说：
> *「帮我做一个展示 GitHub PR 队列和 CI 状态的 SpatialDock 小组件，校验、预览并上传到控制端。」*

技能内置了 `.sdscreen` 契约规范（最多 64 节点、绿色单色描边规范）、离线校验/预览脚本 `spatialdock_widget.py`，以及直连 `http://127.0.0.1:28420` 控制端的上传能力。欢迎分享你做好的屏幕和模版！

### 社区分享广场 & Awesome SpatialDock

访问 **[spatial-dock.eazylee.si/gallery](https://spatial-dock.eazylee.si/gallery)** 即可在线预览、上传、点赞并一键发送到本地控制端，同时支持分享 **整套空间布局模版（`.sdtemplate`）** 与 **单个屏幕小组件（`.sdscreen`）**。

#### Awesome SpatialDock

| 名称 | 类型 | 亮点介绍 | 链接 |
| --- | --- | --- | --- |
| **专注开发工作舱** | 整套空间模版 | 默认无遮挡净空布局（`±60°×±30°`）：左侧待办 + 右侧 Codex + 顶部状态 + 下方 Deck | [在 Gallery 预览](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **极客多屏监控台** | 整套空间模版 | 大视野多屏排布：系统一览 + 天气曲线 + AI 额度条 + 底部 Deck 快捷矩阵 | [在 Gallery 预览](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **极简心流专注模式** | 整套空间模版 | 超低视觉干扰：仅保留上方轻量时钟系统条、左侧待办前三与底部 Deck | [在 Gallery 预览](https://spatial-dock.eazylee.si/gallery?tab=templates) |
| **`system-glance`** | 单个屏幕 | 大号时钟、CPU + 30 点迷你走势图、内存与上下行网速 | [查看屏幕](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/system-glance) |
| **`todo-top3`** | 单个屏幕 | 聚焦当前最重要的前三项待办，不占用侧方整块窗口 | [查看屏幕](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/todo-top3) |
| **`weather-strip`** | 单个屏幕 | 基于 Open-Meteo 的当前温度与未来 6 小时温度走势条 | [查看屏幕](https://github.com/EazyLee30/spatial-dock-screens/tree/main/screens/weather-strip) |

欢迎将你的空间布局模版或 `.sdscreen` 小组件上传到 [spatial-dock.eazylee.si/gallery](https://spatial-dock.eazylee.si/gallery)，或在 [spatial-dock-screens](https://github.com/EazyLee30/spatial-dock-screens) 提交 PR 收录到 Awesome 榜单！

### 反馈与交流

遇到问题、有新想法，或想分享你的空间方案，欢迎提交 [issue](https://github.com/EazyLee30/spatial-dock-panel/issues) 或前往 [社区分享广场](https://spatial-dock.eazylee.si/gallery) 交流展示。

### 许可

SpatialDock Panel 是免费软件，可以免费下载和使用，详见 [LICENSE.md](LICENSE.md)。源代码不公开。

© 2026 EazyLee30
