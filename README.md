<div align="center">

<img src="assets/sunislet_tray.png" alt="SunIslet Logo" width="104" height="104" />

# SunIslet · 太阳屿

**超轻量级纯原生 Windows 11 灵动岛桌面中枢 · 官方版本发布仓库**

*无需安装 · 解压即用 · 仅 ~11 MB · 60 套 AI 驱动逐帧动态表情 · QQ / 微信 / 企业微信 / QQ 邮箱 / 验证码实时上岛*

[![Latest Release](https://img.shields.io/github/v/release/oaggggg/SunIslet?label=正式版下载&color=3B82F6&style=for-the-badge)](https://github.com/oaggggg/SunIslet/releases/latest)
[![Platform](https://img.shields.io/badge/系统要求-Windows%2010%20%2F%2011%20x64-0078D4?style=for-the-badge)](https://github.com/oaggggg/SunIslet/releases/latest)
[![Source Code](https://img.shields.io/badge/源代码仓库-SunIsletCode-111827?style=for-the-badge&logo=github)](https://github.com/oaggggg/SunIsletCode)

[下载最新版本 (Releases)](https://github.com/oaggggg/SunIslet/releases/latest) · [更新日志 (CHANGELOG)](CHANGELOG.md) · [源代码管理仓库 (SunIsletCode)](https://github.com/oaggggg/SunIsletCode)

</div>

---

> **仓库说明**：本仓库 **`oaggggg/SunIslet`** 专用于 **SunIslet 官方正式版与开发版发布、应用内自动更新推送及使用指南**。如需查阅全部 Rust 源代码、提交 Issue / PR 或参与开发构建，请前往代码管理仓库 **[oaggggg/SunIsletCode](https://github.com/oaggggg/SunIsletCode)**。

---

## 三步快速安装与使用

1. **下载便携包**
   前往 **[Releases 最新正式版页面](https://github.com/oaggggg/SunIslet/releases/latest)**，下载：
   - **`SunIslet-1.0.0-windows-x64-portable.zip`**（完整绿色免安装版，约 11 MB，已内置 CLI 工具）
   - 可使用同页附带的 **`SHA256SUMS.txt`** 校验文件完整性。
2. **解压目录**
   解压到任意固定目录（例如 `D:\Apps\SunIslet\`），无需安装 .NET、Electron 或 WebView2 运行时。
3. **双击启动**
   双击运行 **`SunIslet.Windows.exe`**（或 `Start-SunIslet.cmd`），首次启动可设置你的岛宠名称、称呼、生日与可选 DeepSeek API Key。

---

## 核心功能一览

| 模块 | 核心体验亮点 |
| :--- | :--- |
| **智能动态表情引擎** | 内置 **60 套专属逐帧动画 GIF**（基础 20 + 节日 20 + 天气 20），拒绝僵硬贴图。支持 **DeepSeek API** 结合时间、日历节日、当地实时天气、生日与桌面状态智能驱动；未配置 AI 时按情境自动驱动基础表情，遇到节日/天气/生日以非驻留轻提示自然互动。 |
| **DeepSeek AI 伙伴与余额查询** | 支持直接与岛宠对话、状态问候、一键总结暂存区文本；在 `设置 → AI与资料` 中直接在 DeepSeek API 下方 **实时查询账户余额** 并一键刷新。 |
| **QQ / 微信 / 企业微信 / QQ 邮箱** | 自动提取真实官方图标与通知正文；当前正浏览聊天窗口时自动免打扰；点击 QQ 通知精准唤醒聊天主窗口不误跳登录界面；支持安全 **TLS 直连 QQ 邮箱** 实时提醒新邮件。 |
| **验证码智能提取与防泄露** | 自动识别通知与邮件中的 4–8 位动态验证码并整理为一键复制胶囊；**点击复制即刻从内存销毁，最长 90 秒自动清空，绝不落盘、绝不入日志**；开启通知内容隐藏后自动脱敏展示。 |
| **全局媒体实况与副岛** | 毫秒级接入网易云音乐、QQ 音乐、酷狗、汽水、Spotify 等，悬停胶囊即可直接控制 `[词] [上一首] [播放/暂停] [下一首]`；收到消息或系统提醒时自动切换为右侧圆形专辑封面 **副岛**。 |
| **全场景系统 HUD 与四色隐私点** | 音量与屏幕亮度全面上岛（含 100%/0% 触顶反馈及 Windows 11 原生亮度条抑制）、充/放电独立图标、蓝牙、网络、飞行模式、节能模式、夜间模式、移动热点、投影与大小写；**绿（摄像头）/ 橙（麦克风）/ 蓝（定位）/ 紫（录屏）**四色独立区分。 |
| **节日日历、极简专注与双向暂存** | 中国传统公历/农历节日、二十四节气与个人生日月历（附下一个重要日子倒计时）；极简 `[ − ] 30 分钟 [ + ] [ 开始专注 ]` 计时器；文件拖入「暂存」并支持按住 **直接拖出** 到桌面或微信/QQ。 |
| **原生 Win11 体验与自动更新** | 120Hz 阻尼弹簧动效、Windows 11 原生透明磨砂（Acrylic）托盘菜单、统一深色玻璃弹窗、全屏自动隐藏（`Alt + Space` 随时呼出）、投屏防窥与微信截图精准贴合。 |

---

## 更新通道说明（应用内自动更新）

SunIslet 内置更新检测引擎，直接连接本仓库的 GitHub Releases：

- **稳定版（默认）**：仅推送经过完整验证的正式版本（如 `v1.0.0`、`v1.1.0`），推荐日常办公与长期使用。
- **开发版**：包含最新预发布测试版本（带 `-dev` / `-rc` 标识），适合想抢先体验前沿特性的用户。

你可以在岛内 **`设置` → `关于`** 中随时切换 **稳定版 / 开发版**、开关 **开启自动更新** 或点击 **检查更新**；发现新版本时，SunIslet 会在顶部胶囊中主动弹出新版本提醒。

---

## 快捷操作与配置指南

### 常用快捷键与手势
- **`Alt + Space`**：全局呼出 / 收起展开面板（即使全屏自动隐藏时也可呼出）
- **单击顶部胶囊**：展开面板 / 跳转消息聊天窗口 / 一键复制验证码
- **悬停音乐胶囊**：显示快捷歌词开关与切歌控制按钮
- **右键任务栏托盘图标**：唤出 Windows 11 透明磨砂快捷菜单
- **拖拽文件到屏幕顶部**：快速存入「暂存」；在「暂存」中按住文件拖出即可发往桌面或聊天窗口

### 接入 QQ 邮箱实时提醒
1. 登录网页版 QQ 邮箱，进入 **`设置` → `账户`**，开启 **`IMAP/SMTP 服务`** 并获取 16 位授权码。
2. 在 SunIslet 中打开 **`设置` → `AI与资料` → `QQ 邮箱实时接入` → `配置邮箱`**，填入 QQ 邮箱账号与授权码保存即可。
3. 企业微信、微信与 QQ 消息开箱自动支持，无需额外授权码。

---

## 常见问题（FAQ）

**Q：我的 API Key、邮箱授权码与个人资料会上传到服务器吗？**
不会。所有个人资料、DeepSeek API Key 和 QQ 邮箱授权码均仅保存在本机 `%LOCALAPPDATA%\SunIslet\SunIslet\data\` 目录中。网络请求仅直连对应官方服务（`api.deepseek.com`、`imap.qq.com:993`、`api.github.com`）。

**Q：验证码安全吗？会被保存到历史记录或日志里吗？**
绝对不会。验证码仅在内存中临时存活最多 90 秒，点击「复制」后立即从岛上与内存中清除，绝不写入 SQLite 数据库或任何本地文件。

**Q：玩全屏游戏或看全屏视频时会挡住画面吗？**
默认开启「全屏窗口时自动隐藏」，检测到全屏窗口会自动丝滑隐藏并收回窗口区域；需要时随时按 `Alt + Space` 呼出。

**Q：需要反馈 Bug 或提出新功能建议去哪里？**
请前往代码管理仓库 **[oaggggg/SunIsletCode/issues](https://github.com/oaggggg/SunIsletCode/issues)** 提交反馈。

---

## 开源协议

- 应用主体与核心引擎：[GNU GPL v3.0 or later](LICENSE-GPL-3.0)
- 开放实况协议与命令行工具：[Apache License 2.0](LICENSE-APACHE-2.0)
