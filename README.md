<div align="center">

<img src="https://media.hiitun.top/og-image.png" alt="HIITUN Matrix" width="640" />

# HIITUN Matrix（HIITUN 矩阵管理器）

**一屏管理 16 大国内外平台多账号 · 本地优先 · 免费开放 · 支持自有 AI API**

[![Latest Release](https://img.shields.io/github/v/release/0waitgoo/hiitun-matrix?label=Release&color=0ea5a4)](https://github.com/0waitgoo/hiitun-matrix/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%20ARM64-334155)](#下载与安装)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-ef4444)](#许可声明禁止商用)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E6%94%AF%E6%8C%81%E4%BD%9C%E8%80%85-ea4aaa)](#sponsor)

[官方网站](https://media.hiitun.top/) · [下载最新版 v0.1.40](https://github.com/0waitgoo/hiitun-matrix/releases/latest) · [接入第三方 API](#byok) · [支持作者](#sponsor) · [反馈问题](https://github.com/0waitgoo/hiitun-matrix/issues)

</div>

> **仓库说明**：本仓库**仅发布编译后的桌面客户端安装包，不包含源代码**。  
> **免费说明**：矩阵核心功能全面免费开放（最高 999 平台账号、99 运营配置）；采用 **CC BY-NC-ND 4.0** 许可，**严禁商用**。

---

## 客户端介绍

**HIITUN Matrix** 是一款面向自媒体创作者、品牌内容团队与独立开发者的**本地优先桌面工作台**，支持 **Windows 10/11（x64）** 与 **macOS（Apple Silicon M1–M4）**。

告别在十几个浏览器窗口和后台之间反复切换与扫码掉线——在一套界面里完成**账号隔离登录、内容创作与 AI 改写、素材管理、手动群发与自动运营队列**。

### 核心亮点

- **多账号隔离与自动保活**：同平台多账号拥有独立的浏览器环境与本地会话（Persistent Profile），支持为账号单独绑定 HTTP / SOCKS5 代理，减少串联风险与频繁掉线。
- **手动 + 自动双轨发布**：
  - **手动运营**：统一适配图文、纯文本、本地视频及文字首图卡片，一次编辑多平台勾选发布，发布队列与日志独立清晰，支持一键清空所有日志。
  - **自动运营**：配置策略与定时队列，未选中平台自动折叠，适合日常矩阵化稳定更新。
- **本地素材库与数据主权**：草稿、自动运营配置、缓存目录可分别自定义保存位置，账号 Cookie 与素材默认**仅保存在你的电脑本地**，不强制上传云端。
- **浅色毛玻璃 / 深色双主题 & 中英文界面**：直观清爽的桌面 UI，支持中文 / English 即时切换。
- **开箱即用 & 应用内自动检测更新**：安装包内置 Chromium 与 FFmpeg；从 `v0.1.36+` 起支持检查新版本、SHA256 完整性校验与一键升级。
- **免费开放 + 灵活 AI 方案**：既可直接用内置积分 AI，也可免费接入自己的第三方 OpenAI 兼容 API（不扣积分、Key 不上传服务器）。


---

## 界面预览与图文介绍

### 1. 一屏管理 16 大平台 · 免费开放
![HIITUN Matrix 总览](./assets/overview-hero.png)

### 2. AI 自动运营 · 多平台口吻改写
![AI 自动运营预览](./assets/preview-ai-automation.png)

### 3. 账号管理 · 独立环境隔离保活
![账号管理与保活矩阵](./assets/preview-accounts.png)

### 4. 全面免费开放 & 自愿打赏支持
| 免费开放与支持入口 | 免登录打赏页（`/sponsor`） |
| :---: | :---: |
| ![免费版与支持作者入口](./assets/free-and-sponsor.png) | ![免登录打赏页](./assets/sponsor-page.png) |

---

## 支持平台与能力矩阵（16 个平台）

| 区域 | 平台 | 登录与保活 | 发布能力 | 发布模式 |
| --- | --- | :---: | :---: | --- |
| 国内 | 抖音 | ✅ | ✅ | 直接发布 / 草稿 |
| 国内 | 小红书 | — | ✅ | 直接发布 / 草稿 |
| 国内 | 微信视频号 | ✅ | ✅ | 直接发布 / 草稿 |
| 国内 | 微信公众号 | ✅ | ✅ | 直接发布 / 草稿 |
| 国内 | 微博 | ✅ | ✅ | 直接发布 |
| 国内 | 哔哩哔哩 | ✅ | ✅ | 直接发布 / 草稿 |
| 国内 | 今日头条 | ✅ | ✅ | 直接发布 / 草稿 |
| 国内 | 快手 | ✅ | ✅ | 直接发布 |
| 国内 | 搜狐关注流 | ✅ | ✅ | 直接发布 |
| 海外 | X (Twitter) | ✅ | ✅ | 直接发布 |
| 海外 | Instagram | ✅ | ✅ | 直接发布 |
| 海外 | Threads | ✅ | ✅ | 直接发布 |
| 海外 | YouTube | ✅ | ✅ | 直接发布 |
| 海外 | TikTok | ✅ | ✅ | 直接发布 |
| 海外 | Facebook | 🚧 开发中 | 🚧 开发中 | — |
| 海外 | Telegram | 🚧 开发中 | 🚧 开发中 | — |

---

## 下载与安装

请前往 **[GitHub Releases](https://github.com/0waitgoo/hiitun-matrix/releases/latest)** 下载对应系统安装包：

| 平台 | 文件名 | 大小 | SHA256 |
| --- | --- | :---: | --- |
| **Windows 10/11 (x64)** | `HIITUN-Matrix-0.1.40-win-x64-Setup.exe` | 262 MB | `85a356fd6ae5ce69cbb89e92e9791e7b8e59374d81e512e42699d93af6c5792d` |
| **macOS (Apple Silicon)** | `HIITUN-Matrix-0.1.40-mac-arm64.dmg` | 315 MB | `380536973d7f347f1912ca847b6e8908c01f1a26affd31d24c3ac32bd620252d` |
| **国内备用（百度网盘）** | [打开百度网盘](https://pan.baidu.com/s/1_D3eqURs3OxJJCXEMSQhBA?pwd=jndf) | — | 提取码：`jndf`（最新版本请优先在 Releases 下载） |

> 暂不提供 Intel Mac（x64）安装包。

### macOS 首次打开提示
当前 macOS 安装包暂未经过 Apple 签名与公证。若首次打开提示「已损坏」或「无法验证开发者」，请将应用拖入「应用程序」后，在终端执行一次：

```bash
xattr -cr /Applications/HIITUN矩阵管理器.app
```

---

<a id="byok"></a>
## 接入第三方 AI API（自有 Key，零积分消耗）

从 `v0.1.38+` 起，HIITUN Matrix 免费开放 **OpenAI 兼容接口（BYOK）**，你可以直接接入自己的模型服务商或本地模型，**不消耗任何 HIITUN 积分**。

### 配置步骤

1. 打开客户端，点击左下角齿轮进入 **「软件设置」**。
2. 切换到 **「AI 设置」** 标签页。
3. 将「AI 来源」切换为 **「第三方 API（自有 Key）」**。
4. 在「供应商预设」中选择你的服务商（或选择「自定义（OpenAI 兼容）」）。
5. 填入你的 **接口地址** 与 **API Key**（本地 Ollama 可留空）。
6. 点击 **「拉取模型」** 自动获取可用模型列表并选择（也可直接手动输入模型 ID）。
7. 点击 **「测试连接」** 确认连通正常。
8. 点击 **「保存 AI 设置」** 即刻生效。

### 内置供应商预设一览

| 供应商预设 | 默认接口地址 (`baseUrl`) | 默认模型 | 说明 |
| --- | --- | --- | --- |
| **DeepSeek 深度求索** | `https://api.deepseek.com` | `deepseek-flash` | 性价比高，适合日常改写与长文生成 |
| **OpenAI** | `https://api.openai.com` | `gpt-4o-mini` | 自动补全 `/v1/chat/completions` |
| **智谱 GLM** | `https://open.bigmodel.cn/api/paas` | `glm-4-flash` | 自动适配 `/v4/chat/completions` |
| **Moonshot Kimi** | `https://api.moonshot.cn` | `moonshot-v1-8k` | 长文本总结与二创 |
| **通义千问 Qwen** | `https://dashscope.aliyuncs.com/compatible-mode` | `qwen-plus` | 阿里云百炼 OpenAI 兼容模式 |
| **自定义 / 本地 Ollama** | 如 `http://127.0.0.1:11434/v1` | 如 `qwen2.5` / `llama3` | 本地运行完全离线，**API Key 可留空** |

### 两种 AI 模式对比

| 对比项 | HIITUN 积分 AI | 第三方 API（自有 Key） |
| --- | --- | --- |
| 密钥配置 | 无需配置，登录即用 | 自行在服务商申请 Key |
| 计费方式 | 每次成功生成扣除 1 积分 | **不扣 HIITUN 积分**（由服务商计费） |
| 密钥隐私 | — | **仅保存在本地数据库，绝不上传 HIITUN 服务器** |
| 接口兼容 | 云端统一托管 | 支持所有 OpenAI `/chat/completions` 兼容接口，自动补全路径且不会重复 `/v1` |

---

<a id="sponsor"></a>
## 支持作者 / 打赏

**HIITUN Matrix** 目前已全面免费开放（999 平台账号 / 99 运营配置），不设付费墙。如果这个工具帮你省下了大量时间，欢迎通过以下方式支持项目持续更新与维护：

### 方式一：客户端内自愿打赏（全额兑换 AI 积分）
- 在客户端左下角点击 **「☕ 支持作者」**（或进入「套餐与积分」页面）。
- 支持预设档位：**`$1`（一颗糖）/ `$3`（一杯咖啡）/ `$5`（一份奶茶）/ `$10`（一顿简餐）/ `$20`（大力支持）**。
- 支持**任意金额**：**`$0.50 – $1,000.00`**（最多两位小数）。
- **每 `$1` 自动兑换为 `1,000` AI 积分（`$0.01 = 10` 积分）**，一次性支持，**不自动续费**。

### 方式二：网页免登录打赏（Waffo 官方收银台 · 支持任意金额）
- 直接访问：**[https://media.hiitun.top/sponsor](https://media.hiitun.top/sponsor)**（English：[media.hiitun.top/en/sponsor](https://media.hiitun.top/en/sponsor)）
- 或点击本仓库顶部的 **「Sponsor」** 按钮直接跳转。
- 无需注册或登录，填写联系邮箱并选择/输入 **`$0.50 – $1,000.00`** 任意金额即可通过 **Waffo Pancake 官方收银台**一次性支持（不自动续费；不提供发票或收据，后续使用同一邮箱注册或登录客户端可自动获赠 `$1 = 1,000` AI 积分）。
- 若你是首次来访，也欢迎顺手点一颗 **Star ⭐**，或把项目分享给更多创作者朋友！

---

## 联系与反馈

- **WeChat**：`waitgoo`
- **邮箱**：`379941321@qq.com`
- **官网**：https://media.hiitun.top/
- **Issues**：[提交 Bug 或功能建议](https://github.com/0waitgoo/hiitun-matrix/issues)
- **更新日志**：[CHANGELOG.md](./CHANGELOG.md)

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

**HIITUN Matrix** is a free, local-first desktop app for managing multiple accounts across 16 Chinese & global social platforms on **Windows 10/11 (x64)** and **macOS (Apple Silicon)** — featuring isolated browser profiles, manual & automated publishing queues, local media library, dual light/dark glass UI, built-in Chromium/FFmpeg, and SHA256-verified in-app updates.

- **Bring Your Own AI API (BYOK, Free / 0 Credits):** Go to **Settings → AI 设置 → 第三方 API（自有 Key）** to connect DeepSeek, OpenAI, Zhipu GLM, Moonshot Kimi, Qwen, or any OpenAI-compatible / local Ollama endpoint. API keys stay strictly on your local machine and are never uploaded to HIITUN servers.
- **Support the Author:** Click **☕ 支持作者** inside the app to chip in any one-time amount (`$0.50–$1,000`), automatically converted into AI points (`$1 = 1,000 pts`, no auto-renewal), or click the **Sponsor** button at the top of this repo.
- **Binaries Only & Non-Commercial License:** This repository distributes **compiled installers only — no source code is published**. Licensed under **[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)** — free for personal, non-commercial use only.
