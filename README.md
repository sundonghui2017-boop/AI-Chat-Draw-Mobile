<div align="center">

# 🤖 AI Chat & Draw Mobile

**English** · [中文](#中文说明)

A lightweight, mobile-first AI chat and drawing web app — one self-contained HTML file, no build step, no CDN, works offline.

[![GitHub](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-blue)](https://pages.github.com)
![Single File](https://img.shields.io/badge/single%20file-%E2%9C%93-brightgreen)
![No Build](https://img.shields.io/badge/no%20build-%E2%9C%93-orange)
![Offline](https://img.shields.io/badge/dependencies-inlined%20%E2%9C%93-blueviolet)

**📘 [Engineering notes](./ENGINEERING.md)** — how the streaming layer, render pipeline and storage are built, and the bugs each one solves.

</div>

---

<p align="center">
Every dependency is inlined into <code>index.html</code>. Open the file and it runs — no server, no package manager, no network calls for assets.
</p>

---

## 📋 Features

| Feature | Description |
|:---|:---|
| **💬 AI Chat** | Streaming output, context memory, Markdown rendering and code highlighting |
| **🎨 AI Drawing** | DALL-E 3 and other image models, with favorites and image management |
| **🔌 Multi-Provider** | Configure multiple API providers (OpenAI-compatible) and switch with one click |
| **🔎 Web Search** | Built-in search tool the model can call during a conversation |
| **🖼️ Message to Image** | Export any conversation as an image |
| **☁️ Gist Sync** | Back up and restore settings through a GitHub Gist |
| **📱 Mobile First** | Tuned for phones, adapts cleanly to desktop |
| **📂 Conversations** | Create, delete, rename, favorite conversations and images |
| **📎 Attachments** | Upload images, PDFs and text files with preview |
| **💾 Local Storage** | IndexedDB + localStorage, dual persistence |
| **🔧 Customization** | Temperature, Top-P, context length, reasoning effort, system prompts |
| **📤 Import / Export** | Encrypted export for cross-device migration |

---

## 🚀 Quick Start

### Direct use

Open [`index.html`](./index.html) in a browser. That's it — everything is bundled.

### Deploy to GitHub Pages

| Step | Action |
|:---:|:---|
| 1 | Fork this repository |
| 2 | Go to Settings → Pages |
| 3 | Under Source, select "Deploy from a branch" |
| 4 | Select the `main` branch / root, then Save |
| 5 | Visit `https://your-username.github.io/repo-name` |

---

## 📖 Usage

### ⚙️ Configure an API provider

1. Click **⚙️ Provider & Settings** in the bottom left
2. Fill in the API BaseURL and key (any OpenAI-compatible endpoint)
3. Click "Fetch" to load the available models
4. Select a model and click "Save & Apply"

Your key and settings stay in the browser (localStorage / IndexedDB) — nothing is sent anywhere except the API endpoint you configure.

### 💬 Chat

| Action | How |
|:---:|:---|
| ⌨️ | Type a question and press Enter to send |
| 📝 | Shift+Enter for a newline |
| 🔄 | Copy, regenerate or delete any message |

### 🎨 Drawing

| Action | How |
|:---:|:---|
| 🖌️ | Switch to drawing mode and enter a prompt |
| 🖼️ | Select size and model, then click "Start Drawing" |

### 🔒 Access password (optional)

The settings panel can be protected by a password. This build ships **without** a password set, so the panel opens freely. To enable one, set `window.__PWD__.defaultPwd` before the inline script runs, or change it in your own build.

---

## 🛠️ Tech Stack

| Library | Purpose | Delivery |
|:---|:---|:---|
| [Tailwind CSS](https://tailwindcss.com) (Play CDN build) | CSS utility framework | inlined |
| [marked.js](https://marked.js.org) | Markdown parser | inlined |
| [highlight.js](https://highlightjs.org) | Code syntax highlighting | inlined |
| [DOMPurify](https://github.com/cure53/DOMPurify) | XSS protection | inlined |
| [html2canvas](https://html2canvas.hertzen.com) | Conversation → image export | inlined |

> 📌 No external asset requests at runtime. The only network traffic is the API calls you configure yourself.

---

## 📁 Project Structure

```
📦 AI-Chat-Draw-Mobile
├── 📄 index.html        # Single-page app — every library inlined
├── 📄 README.md         # Documentation
├── 📄 ENGINEERING.md    # Engineering notes: architecture and solved problems
└── 📄 LICENSE           # MIT License
```

---

## 📄 License

<div align="center">

This project is open source under the [MIT License](./LICENSE). You are free to use, modify and distribute it.

**© 2024 AI Chat & Draw Mobile**

</div>

---

## 中文说明

<details>
<summary>展开中文版（点击展开）</summary>

### 简介

一个轻量级的移动端 AI 聊天与绘图 Web 应用。**全部依赖已内联进单个 HTML 文件**，不依赖 CDN、不需构建工具，断网也能打开（仅调用你自己配置的 API）。

### 特性

| 特性 | 说明 |
|:---|:---|
| **💬 AI 聊天** | 流式输出、上下文记忆、Markdown 渲染、代码高亮 |
| **🎨 AI 绘图** | 支持 DALL-E 3 等绘图模型，图片收藏与管理 |
| **🔌 多线路管理** | 配置多个 OpenAI 兼容 API 提供商，一键切换 |
| **🔎 智能搜索** | 对话中可调用内置搜索工具 |
| **🖼️ 消息转图片** | 整段对话一键导出为图片 |
| **☁️ Gist 云同步** | 通过 GitHub Gist 备份与恢复配置 |
| **📱 移动优先** | 手机端深度优化，完美适配 PC |
| **📂 对话管理** | 新建、删除、重命名，收藏对话与图片 |
| **📎 附件上传** | 图片、PDF、文本文件上传与预览 |
| **💾 本地存储** | IndexedDB + localStorage 双重保障 |
| **🔧 自定义设置** | 温度、Top-P、上下文数、推理强度、系统提示词 |
| **📤 导入/导出** | 加密导出，跨设备迁移 |

### 快速开始

直接打开 [`index.html`](./index.html) 即可使用，所有依赖已内联，无需服务器。

部署到 GitHub Pages：Fork 本仓库 → Settings → Pages → Source 选择 "Deploy from a branch" → 选择 `main` 分支 / root → Save → 访问 `https://你的用户名.github.io/仓库名`。

### 使用说明

**配置线路**：点击左下角 ⚙️ 线路与设置 → 填写 API 的 BaseURL 和密钥 → 点击「获取」拉取可用模型 → 选择模型，点击「保存应用」。

**对话**：输入问题按 Enter 发送，Shift+Enter 换行，每条消息可复制、重新生成、删除。

**绘图**：切换到绘图模式并输入提示词 → 选择尺寸和模型 → 点击「开始绘制」。

**访问口令**：设置面板支持口令保护。本发布版默认未设置口令（可直接打开）；需要时自行设置 `window.__PWD__.defaultPwd`。

### 开源协议

本项目基于 **MIT License** 开源，您可以自由使用、修改和分发。

</details>
