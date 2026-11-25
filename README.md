<div align="center">

<img src="assets/sunislet_tray.png" alt="SunIslet Logo" width="104" height="104" />

# SunIslet · 太阳屿

**超轻量级纯原生 Windows 11 灵动岛桌面中枢 · 官方版本发布仓库**

*官方 Windows 安装包 · 太阳雨美学配色 · 100% 岛内原生设置零弹窗 · 四色呼吸灯 · 省市天气关怀 · 闲置仅 ~16 MB*

[![Latest Release](https://img.shields.io/github/v/release/oaggggg/SunIslet?label=正式版下载&color=F59E0B&style=for-the-badge)](https://github.com/oaggggg/SunIslet/releases/latest)
[![Platform](https://img.shields.io/badge/系统要求-Windows%2010%20%2F%2011%20x64-38BDF8?style=for-the-badge)](https://github.com/oaggggg/SunIslet/releases/latest)
[![Source Code](https://img.shields.io/badge/源代码仓库-SunIsletCode-111827?style=for-the-badge&logo=github)](https://github.com/oaggggg/SunIsletCode)

[下载 Windows 安装包 (v1.0.1)](https://github.com/oaggggg/SunIslet/releases/latest) · [更新日志 (CHANGELOG)](CHANGELOG.md) · [源代码管理仓库 (SunIsletCode)](https://github.com/oaggggg/SunIsletCode)

</div>

---

> **仓库说明**：本仓库 **`oaggggg/SunIslet`** 专用于 **SunIslet 官方正式版与开发版 Windows 安装包发布、应用内自动更新推送及使用指南**。如需查阅全部 Rust 源代码、提交 Issue / PR 或参与开发构建，请前往代码管理仓库 **[oaggggg/SunIsletCode](https://github.com/oaggggg/SunIsletCode)**。

---

## 三步快速安装与使用

1. **下载官方安装包**
   前往 **[Releases 最新正式版页面](https://github.com/oaggggg/SunIslet/releases/latest)**，下载：
   - **`SunIslet-1.0.1-windows-x64-setup.exe`**（官方 Windows 安装程序，约 9 MB，支持一键覆盖升级，无需安装 .NET / WebView2 / Electron）
   - 可使用同页附带的 **`SHA256SUMS.txt`** 校验文件完整性。
2. **运行安装向导**
   双击安装程序，按提示完成安装（可按需勾选「创建桌面快捷方式」与「开机自动启动 SunIslet」）。
3. **岛内直接开启体验**
   首次启动将直接在灵动岛内平滑展开资料填写表单（支持中文拼音输入法，零外部弹窗），填写岛宠名称、称呼、生日与年龄后即刻使用。

---

## 核心功能一览

| 模块 | 核心体验亮点 |
| :--- | :--- |
| **太阳雨（Sunshower）美学与丝滑展开** | 全面适配太阳雨配色：深邃雨幕青灰磨砂底色搭配暖阳金琥珀主色与晴雨天蓝点缀；重构连续弹簧 `expand_spring` 展开收起逻辑，闲置内存压低至 **~16 MB**、CPU 占用 **< 0.3%**。 |
| **100% 岛内原生设置（零弹窗）** | 移除全部外部设置窗口！个人基础信息、首次使用引导与 DeepSeek API Key 均在岛内原生中文输入法直接编辑并支持粘贴，体验浑然一体。 |
| **省市级天气关怀与一日一次节庆** | 优先调用 Windows 原生定位（无惧代理偏移）并精准获取所在 **省 / 市** 实时天气，降雨/降雪/大风/高温/降温时智能提示带伞添衣；**生日与节日当天仅展示一次**，绝不重复打扰。 |
| **四色呼吸灯与全场景系统 HUD** | 摄像头（绿）、麦克风（橙）、系统定位（天蓝，完整支持 UWP/桌面定位）、录屏（紫）全面升级为柔和 **四色呼吸灯**；音量（修复 34%–66% 图标并精简文案）、屏幕亮度、充/放电、蓝牙、网络、飞行/节能/夜间模式、热点、投影全面上岛。 |
| **QQ 防卡死对象直达与免配 QQ 邮箱** | 修复点击 QQ 通知卡死与未切换对应会话对象的问题；**QQ 邮箱、QQ、微信、企业微信全部零配置自动接入**；动态验证码支持一键复制即焚，绝不落盘。 |
| **滚轮点切日历、音乐副岛与双向暂存** | 日历升级为鼠标滚轮上下翻月 + 右侧短滚动条与定位圆点切换；悬停音乐胶囊直控切歌歌词，来消息自动移至圆形封面副岛；支持文件拖入「暂存」并原生 OLE 拖出。 |
| **精致「关于」页与双通道更新** | 展示官方 SunIslet 图标与 `Version 1.0.1` 实时动态检查更新；更新通道改为下拉/上拉列表切换 **正式版 / 开发版**，底部内置一键 **点个 Star**。 |

---

## 更新通道说明（应用内自动更新）

SunIslet 内置动态更新检测引擎，直接连接本仓库的 GitHub Releases：

- **正式版（默认）**：仅推送经过完整验证的正式版安装包（如 `v1.0.1`、`v1.1.0`），推荐日常长期使用。
- **开发版**：包含最新预发布测试版本（带 `-dev` / `-rc` 标识），适合想抢先体验前沿特性的用户。

打开岛内 **`设置` → `关于`** 即可在 `Version` 下方实时自动检测更新，并随时通过下拉列表切换 **正式版 / 开发版** 或开启后台自动更新。

---

## 常见问题（FAQ）

**Q：我的 API Key 与个人资料会上传到第三方服务器吗？**
不会。所有个人资料、DeepSeek API Key 与本地设置均仅保存在本机 `%LOCALAPPDATA%\SunIslet\SunIslet\data\` 目录中。网络请求仅直连对应官方服务（`api.deepseek.com`、`api.github.com` 及公开天气接口）。

**Q：验证码安全吗？会被保存到历史记录或日志里吗？**
绝对不会。验证码仅在内存中临时存活最多 90 秒，点击「复制」后立即从岛上与内存中清除，绝不写入 SQLite 数据库或任何本地文件。

**Q：覆盖安装新版本会丢失我的配置吗？**
不会。使用新版 `SunIslet-x.y.z-windows-x64-setup.exe` 安装包覆盖安装时，会自动平滑关闭旧版进程并完整保留 `%LOCALAPPDATA%\SunIslet\` 下的所有个人资料与设置。

**Q：需要反馈 Bug 或提出新功能建议去哪里？**
请前往代码管理仓库 **[oaggggg/SunIsletCode/issues](https://github.com/oaggggg/SunIsletCode/issues)** 提交反馈。如果喜欢 SunIslet，欢迎点击右上角 **Star** 支持我们！

---

## 开源协议

- 应用主体与核心引擎：[GNU GPL v3.0 or later](LICENSE-GPL-3.0)
- 开放实况协议与命令行工具：[Apache License 2.0](LICENSE-APACHE-2.0)
