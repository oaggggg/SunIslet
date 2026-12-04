# SunIslet（太阳屿）

> 基于 **Tauri 2 + Rust + React + Vite** 构建的 Windows 桌面灵动交互岛。**闭源软件，保留所有权利。**

- **最新版本**：v1.1.3 Beta（Windows 10 / Windows 11 64 位）· [代码仓库](https://github.com/oaggggg/SunIsletCode)
- **版本下载**：[GitHub Releases](https://github.com/oaggggg/SunIslet/releases) · [Gitee Releases](https://gitee.com/oaggggg/SunIslet/releases)
- **问题反馈**：`oaggggg@qq.com`

## 核心功能

- **岛宠与外观**：岛宠小猫咪（4 种花色与自定义昵称）、黑 / 白 / 毛玻璃外观、流光光效与悬浮/条形贴顶模式。
- **通知与通信**：QQ / 微信消息与语音视频通话上岛、QQ 邮箱与 Gmail 监听及验证码一键复制。
- **音乐与天气日历**：网易云音乐三行歌词与进度拖动、动态天气与逐小时/5 日预报、农历节气日历。
- **AI 与效率**：Antigravity 授权实时同步 Gemini 及 Claude / GPT 限额、Token 热力图、剪贴板历史（含图片）与文件浮坞。
- **系统集成**：音量/亮度/电池/蓝牙/热点上岛、四色隐私指示灯、全局快捷键与 GitHub / Gitee 双源智能更新。

## 本地开发与打包

```bash
pnpm install
pnpm tauri dev
pnpm tauri build --bundles nsis
```
