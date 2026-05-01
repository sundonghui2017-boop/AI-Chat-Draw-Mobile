# AI Chat & Draw Mobile

一个轻量级的移动端 AI 聊天与绘图 Web 应用，单个 HTML 文件即可运行，无需构建工具，支持多 API 提供商线路管理。

## 特性

- **💬 AI 聊天** - 支持流式输出、上下文记忆、Markdown 渲染、代码高亮
- **🎨 AI 绘图** - 支持 DALL-E 3 等绘图模型，图片收藏与管理
- **🔌 多线路管理** - 可配置多个 API 提供商线路，一键切换
- **📱 移动优先** - 针对手机端深度优化，完美适配 PC 端
- **📂 对话管理** - 新建、删除、重命名对话，支持收藏对话与图片
- **📎 附件上传** - 支持图片、文本文件上传与预览
- **💾 本地存储** - 使用 IndexedDB + localStorage 双重存储，数据安全可靠
- **☁️ 坚果云同步** - 支持 WebDAV 协议将配置同步到云端
- **🔧 自定义设置** - 可调节温度、Top-P、上下文数、系统提示词等参数
- **📤 配置导入/导出** - 加密导出配置，方便跨设备迁移

## 快速开始

### 直接使用

直接打开 [index.html](./index.html) 即可使用，推荐部署到静态服务器（如 GitHub Pages、Vercel 等）以获得更好体验。

### 部署到 GitHub Pages

1. Fork 本仓库
2. 进入仓库 Settings → Pages
3. 在 "Source" 中选择 "Deploy from a branch"
4. 选择 `main` 分支，根目录，点击 Save
5. 等待几分钟后即可通过 `https://你的用户名.github.io/仓库名` 访问

## 使用说明

### 配置 API 线路

1. 点击左下角 **⚙️ 线路与设置**
2. 在设置弹窗中填写 API 的 BaseURL 和密钥
3. 点击「获取」拉取可用模型列表
4. 选择需要的模型，点击「保存应用」

### 对话

- 在输入框输入问题，按 Enter 发送
- 支持 Shift+Enter 换行
- 每条消息支持复制、重新生成、删除

### 绘图

- 切换到绘图模式，输入提示词
- 选择尺寸和模型，点击「开始绘制」

## 技术栈

| 库 | 用途 | CDN |
|---|---|---|
| [Tailwind CSS](https://tailwindcss.com) | CSS 工具类框架 | cdn.tailwindcss.com |
| [marked.js](https://marked.js.org) | Markdown 解析 | BootCDN |
| [highlight.js](https://highlightjs.org) | 代码语法高亮 | BootCDN |
| [DOMPurify](https://github.com/cure53/DOMPurify) | XSS 防护清洗 | BootCDN |

所有依赖均通过国内 CDN（BootCDN）加载，确保中国大陆网络环境下的访问速度。

## 项目结构

```
├── index.html          # 单页应用，所有代码集中在此文件
├── README.md           # 项目说明文档
├── LICENSE             # 开源许可证
└── .gitignore          # Git 忽略配置
```

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
