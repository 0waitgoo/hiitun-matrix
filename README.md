# HIITUN Matrix（HIITUN 矩阵管理器）

> **仅发布编译后的桌面客户端安装包，不包含源代码。**  
> **本软件全面免费开放（仅云端 AI 写作可选按需使用积分），采用 CC BY-NC-ND 4.0 许可，严禁商业用途。**

**HIITUN Matrix** 是一款面向自媒体创作者的本地优先桌面工作台，支持 Windows 10/11（x64）与 macOS（Apple Silicon）。一屏管理国内外 **16 个平台**多账号，隔离环境保活，支持 AI 内容适配与手动 / 自动双轨发布；草稿、素材与账号登录态默认仅保存在你的电脑本机。

🌐 **官方网站**：[https://media.hiitun.top/](https://media.hiitun.top/)  
📦 **最新版本下载**：[GitHub Releases (`v0.1.40`)](https://github.com/0waitgoo/hiitun-matrix/releases/latest)

---

## 下载安装

请前往 **[Releases 页面](https://github.com/0waitgoo/hiitun-matrix/releases/latest)** 下载对应系统安装包：

| 平台 | 安装包 | 说明 |
| --- | --- | --- |
| **Windows 10 / 11 (x64)** | `HIITUN-Matrix-0.1.40-win-x64-Setup.exe` | 内置 Chromium 与 FFmpeg，安装即用 |
| **macOS (Apple Silicon / M1–M4)** | `HIITUN-Matrix-0.1.40-mac-arm64.dmg` | 内置 Chromium 与 FFmpeg（暂不提供 Intel Mac 版） |
| **国内备用（百度网盘）** | [点击打开百度网盘](https://pan.baidu.com/s/1_D3eqURs3OxJJCXEMSQhBA?pwd=jndf) | 提取码：`jndf`（最新版请优先在 Releases 下载） |

### macOS 首次打开提示
当前 macOS 安装包暂未经过 Apple 签名与公证。若首次打开提示「已损坏」或「无法验证开发者」，拖入「应用程序」后在终端执行一次：

```bash
xattr -cr /Applications/HIITUN矩阵管理器.app
```

---

## 核心特性

- **16 大国内外平台统一管理**：
  - 国内（10）：抖音、小红书、微信视频号、微信公众号、微博、哔哩哔哩、今日头条、知乎、快手、搜狐关注流
  - 海外（6）：X (Twitter)、Instagram、Facebook、YouTube、TikTok、Telegram
- **多号隔离与自动保活**：同平台多账号独立浏览器环境运行，定时巡检降低扫码掉线。
- **手动 + 自动双轨分发**：支持图文 / 纯文本 / 本地视频 / 排版卡片手动群发，以及独立的 AI 自动运营队列。
- **本地素材库 & 本地优先**：草稿、素材与账号 Cookie 留在本机，不强制上传云端。
- **自带第三方 API（免积分）**：支持在「软件设置 → AI 设置」接入自己的 OpenAI 兼容接口（DeepSeek、OpenAI、智谱 GLM、Moonshot Kimi、通义千问 Qwen、本地 Ollama 等），支持一键拉取模型与连通性测试。
- **应用内检测更新**：从 `v0.1.36+` 起内置自动检测与下载校验（SHA256）。

---

## 免费开放 & 支持作者

- **全部矩阵客户端功能免费开放**（最高 999 个平台账号、99 个运营配置）。
- 仅在选用 HIITUN 云端 AI 写作时按需使用积分（`$1 = 1,000` 积分）；接入你自己的第三方 API 完全免费不扣积分。
- 如果觉得好用，欢迎在软件左下角点击 **「☕ 支持作者」**（或「套餐与积分」页），支持任意金额（`$0.50–$1,000`），**支持金额将全额兑换为 AI 积分**。

---

## 联系与反馈

- **WeChat**：`waitgoo`
- **邮箱**：`379941321@qq.com`
- **官网**：https://media.hiitun.top/
- **Issues**：[提交问题或建议](https://github.com/0waitgoo/hiitun-matrix/issues)

---

## 许可声明（禁止商用）

[![CC BY-NC-ND 4.0](https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.zh-hans)

本项目发布的客户端安装包及相关文档采用 **[署名-非商业性使用-禁止演绎 4.0 国际（CC BY-NC-ND 4.0）](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.zh-hans)** 协议许可。

**严格禁止以下行为：**
1. **禁止商业用途**：不得以任何形式出售、付费代装、打包收费、嵌入商业产品或用于商业分发。
2. **禁止演绎与篡改**：不得反编译、破解、修改、重新打包或移除署名后二次分发。
3. **保留源代码权利**：本仓库仅提供编译后的桌面客户端安装包，源代码不对外开放，著作权归作者所有。

---

## English Summary

**HIITUN Matrix** is a free, local-first desktop app for managing multiple social media accounts across 16 Chinese & global platforms on Windows 10/11 (x64) and macOS (Apple Silicon).  
This repository distributes **compiled client installers only — no source code is published**.

Licensed under **[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)** — **free for personal, non-commercial use only**. Commercial redistribution, resale, modification, or derivative works are strictly prohibited.
