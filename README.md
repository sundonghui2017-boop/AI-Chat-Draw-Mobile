<div align="center">

# 🤖 AI Chat & Draw Mobile

**English** · [中文](#中文说明)

A lightweight, mobile-first AI chat and drawing web app that runs from a single HTML file.

[![GitHub](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-blue)](https://pages.github.com)
![Single File](https://img.shields.io/badge/single%20file-%E2%9C%93-brightgreen)
![No Build](https://img.shields.io/badge/no%20build-%E2%9C%93-orange)

</div>

---

<p align="center">
Runs as a single HTML file, no build tools required. Supports multi-provider API management.
</p>

---

## 📋 Features

| Feature | Description |
|:---|:---|
| **💬 AI Chat** | Streaming output, context memory, Markdown rendering and code highlighting |
| **🎨 AI Drawing** | DALL-E 3 and other image models, with favorites and image management |
| **🔌 Multi-Provider** | Configure multiple API providers and switch with one click |
| **📱 Mobile First** | Tuned for phones, adapts cleanly to desktop |
| **📂 Conversations** | Create, delete, rename, favorite conversations and images |
| **📎 Attachments** | Upload images and text files with preview |
| **💾 Local Storage** | IndexedDB + localStorage, dual persistence |
| **☁️ Cloud Sync** | Sync configuration over WebDAV |
| **🔧 Customization** | Temperature, Top-P, context length, system prompts |
| **📤 Import / Export** | Encrypted export for cross-device migration |

---

## 🚀 Quick Start

### Direct use

Open [`index.html`](./index.html) in a browser. Deploying to a static server is recommended for the best experience.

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
2. Fill in the API BaseURL and key
3. Click "Fetch" to load the available models
4. Select a model and click "Save & Apply"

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

---

## 🛠️ Tech Stack

| Library | Purpose | CDN |
|:---|:---|:---|
| [Tailwind CSS](https://tailwindcss.com) | CSS utility framework | cdn.tailwindcss.com |
| [marked.js](https://marked.js.org) | Markdown parser | BootCDN |
| [highlight.js](https://highlightjs.org) | Code syntax highlighting | BootCDN |
| [DOMPurify](https://github.com/cure53/DOMPurify) | XSS protection | BootCDN |

> 📌 All dependencies load from BootCDN for fast access in mainland China.

---

## 📁 Project Structure

```
📦 AI-Chat-Draw-Mobile
├── 📄 index.html       # Single-page app (all code in one file)
├── 📄 README.md        # Documentation
├── 📄 LICENSE          # MIT License
└── 📄 .gitignore       # Git ignore rules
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

一个轻量级的移动端 AI 聊天与绘图 Web 应用，单个 HTML 文件即可运行，无需构建工具，支持多 API 提供商线路管理。

### 特性

| 特性 | 说明 |
|:---|:---|
| **💬 AI 聊天** | 流式输出、上下文记忆、Markdown 渲染、代码高亮 |
| **🎨 AI 绘图** | 支持 DALL-E 3 等绘图模型，图片收藏与管理 |
| **🔌 多线路管理** | 配置多个 API 提供商，一键切换 |
| **📱 移动优先** | 手机端深度优化，完美适配 PC |
| **📂 对话管理** | 新建、删除、重命名，收藏对话与图片 |
| **📎 附件上传** | 图片、文本文件上传与预览 |
| **💾 本地存储** | IndexedDB + localStorage 双重保障 |
| **☁️ 云端同步** | 通过 WebDAV 协议同步配置 |
| **🔧 自定义设置** | 温度、Top-P、上下文数、系统提示词 |
| **📤 导入/导出** | 加密导出，跨设备迁移 |

### 快速开始

直接打开 [`index.html`](./index.html) 即可使用，推荐部署到静态服务器以获得更好体验。

部署到 GitHub Pages：Fork 本仓库 → Settings → Pages → Source 选择 "Deploy from a branch" → 选择 `main` 分支 / root → Save → 访问 `https://你的用户名.github.io/仓库名`。

### 使用说明

**配置线路**：点击左下角 ⚙️ 线路与设置 → 填写 API 的 BaseURL 和密钥 → 点击「获取」拉取可用模型 → 选择模型，点击「保存应用」。

**对话**：输入问题按 Enter 发送，Shift+Enter 换行，每条消息可复制、重新生成、删除。

**绘图**：切换到绘图模式并输入提示词 → 选择尺寸和模型 → 点击「开始绘制」。

### 项目结构

```
📦 AI-Chat-Draw-Mobile
├── 📄 index.html       # 单页应用（所有代码集中在此）
├── 📄 README.md        # 项目说明
├── 📄 LICENSE          # 开源许可证（MIT）
└── 📄 .gitignore       # Git 忽略配置
```

### 开源协议

本项目基于 **MIT License** 开源，您可以自由使用、修改和分发。

</details>
