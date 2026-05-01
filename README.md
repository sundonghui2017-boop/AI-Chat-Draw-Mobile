<div align="center">

# 🤖 AI Chat & Draw Mobile

**🇨🇳 中文** · **🇺🇸 English**

一个轻量级的移动端 AI 聊天与绘图 Web 应用 · A lightweight mobile-first AI chat and drawing Web app

[![GitHub](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-blue)](https://pages.github.com)
![Single File](https://img.shields.io/badge/single%20file-%E2%9C%93-brightgreen)
![No Build](https://img.shields.io/badge/no%20build-%E2%9C%93-orange)

</div>

---

<p align="center">
单个 HTML 文件即可运行，无需构建工具，支持多 API 提供商线路管理。<br>
<em>Runs as a single HTML file, no build tools required. Supports multi-provider API management.</em>
</p>

---

## 📋 特性 Features

| 🇨🇳 中文 | 🇺🇸 English |
|:---|:---|
| **💬 AI 聊天** — 流式输出、上下文记忆、Markdown 渲染、代码高亮 | **💬 AI Chat** — Streaming output, context memory, Markdown rendering & code highlighting |
| **🎨 AI 绘图** — 支持 DALL-E 3 等绘图模型，图片收藏与管理 | **🎨 AI Drawing** — DALL-E 3 & other models, image favorites & management |
| **🔌 多线路管理** — 配置多个 API 提供商，一键切换 | **🔌 Multi-Provider** — Configure multiple API providers, switch with one click |
| **📱 移动优先** — 手机端深度优化，完美适配 PC | **📱 Mobile First** — Optimized for mobile, perfectly adapted for PC |
| **📂 对话管理** — 新建、删除、重命名，收藏对话与图片 | **📂 Conversations** — Create, delete, rename, favorite conversations & images |
| **📎 附件上传** — 图片、文本文件上传与预览 | **📎 Attachments** — Upload images & text files with preview |
| **💾 本地存储** — IndexedDB + localStorage 双重保障 | **💾 Local Storage** — IndexedDB + localStorage dual storage |
| **☁️ 云端同步** — 通过 WebDAV 协议同步配置 | **☁️ Cloud Sync** — Sync configs via WebDAV protocol |
| **🔧 自定义设置** — 温度、Top-P、上下文数、系统提示词 | **🔧 Customization** — Temperature, Top-P, context count, system prompts |
| **📤 导入/导出** — 加密导出，跨设备迁移 | **📤 Import/Export** — Encrypted export for cross-device migration |

---

## 🚀 快速开始 Quick Start

### 直接使用 Direct Use

直接打开 [`index.html`](./index.html) 即可使用，推荐部署到静态服务器以获得更好体验。

Simply open [`index.html`](./index.html). Deploy to a static server for the best experience.

### 部署到 GitHub Pages

| 步骤 | 🇨🇳 中文 | 🇺🇸 English |
|:---:|:---|:---|
| 1 | Fork 本仓库 | Fork this repository |
| 2 | 进入 Settings → Pages | Go to Settings → Pages |
| 3 | Source 选择 "Deploy from a branch" | Under Source, select "Deploy from a branch" |
| 4 | 选择 `main` 分支 / root，点击 Save | Select `main` branch / root, click Save |
| 5 | 访问 `https://你的用户名.github.io/仓库名` | Visit `https://your-username.github.io/repo-name` |

---

## 📖 使用说明 Usage

### ⚙️ 配置 API 线路 Configure API Provider

1. 点击左下角 **⚙️ 线路与设置** / Click **⚙️ Provider & Settings** in the bottom left
2. 填写 API 的 BaseURL 和密钥 / Fill in the API BaseURL and key
3. 点击「获取」拉取可用模型 / Click "Fetch" to load available models
4. 选择模型，点击「保存应用」 / Select a model and click "Save & Apply"

### 💬 对话 Chat

| 操作 | 🇨🇳 中文 | 🇺🇸 English |
|:---:|:---|:---|
| ⌨️ | 输入问题，按 Enter 发送 | Type a question and press Enter to send |
| 📝 | Shift+Enter 换行 | Shift+Enter for newline |
| 🔄 | 每条消息可复制、重新生成、删除 | Copy, regenerate, or delete each message |

### 🎨 绘图 Drawing

| 操作 | 🇨🇳 中文 | 🇺🇸 English |
|:---:|:---|:---|
| 🖌️ | 切换到绘图模式，输入提示词 | Switch to drawing mode and enter a prompt |
| 🖼️ | 选择尺寸和模型，点击「开始绘制」 | Select size & model, click "Start Drawing" |

---

## 🛠️ 技术栈 Tech Stack

| 库 Library | 用途 Purpose | CDN |
|:---|---:|:---|
| [Tailwind CSS](https://tailwindcss.com) | CSS 工具类框架 / CSS utility framework | cdn.tailwindcss.com |
| [marked.js](https://marked.js.org) | Markdown 解析 / Markdown parser | BootCDN |
| [highlight.js](https://highlightjs.org) | 代码语法高亮 / Code syntax highlighting | BootCDN |
| [DOMPurify](https://github.com/cure53/DOMPurify) | XSS 防护 / XSS protection | BootCDN |

> 📌 所有依赖通过国内 CDN（BootCDN）加载，确保中国大陆访问速度。
>
> *All dependencies are loaded via BootCDN for fast access in mainland China.*

---

## 📁 项目结构 Project Structure

```
📦 AI-Chat-Draw-Mobile
├── 📄 index.html       # 单页应用（所有代码集中在此）
│                       # Single-page app (all code in one file)
├── 📄 README.md        # 项目说明 / Documentation
├── 📄 LICENSE          # 开源许可证 / License (MIT)
└── 📄 .gitignore       # Git 忽略配置 / Git ignore rules
```

---

## 📄 开源协议 License

<div align="center">

本项目基于 **MIT License** 开源，您可以自由使用、修改和分发。

*This project is open source under the [MIT License](./LICENSE). You are free to use, modify, and distribute it.*

**© 2024 AI Chat & Draw Mobile**

</div>
