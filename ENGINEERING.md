<div align="center">

# Engineering Notes

**How a 5,800-line single-file chat client is built, and the problems it had to solve**

[中文摘要](#中文摘要) · [Back to README](./README.md)

</div>

---

## 1. Design constraints

Every decision below follows from four constraints that were set before the first line:

| Constraint | Consequence |
|:---|:---|
| **One file, no build step** | No bundler, no framework, no tree-shaking. Libraries are inlined; the shipped `index.html` is the source. |
| **Mobile-first** | 100% viewport layout, safe-area insets, virtual-keyboard behaviour, touch gestures (long-press), no hover-only affordances. |
| **Runs anywhere** | Must work from `file://` on a phone, from GitHub Pages under a sub-path, and offline after first load. |
| **Local-only data** | No backend. Conversations, images and keys live in IndexedDB / localStorage; the only network traffic is the API call the user configures. |

Current size: **5,814 lines**, ~336 KB of source (1.15 MB with every dependency inlined), **248 functions**, 9 self-contained modules.

---

## 2. Problems that needed real work

Each item is a bug class that showed up in practice, not a feature request.

### 2.1 SSE streams break JSON mid-object

**Problem.** A server-sent-event chunk can be cut at any byte: `data: {"choi` followed by `ces":[...]}` in the next TCP packet. A naive `JSON.parse` per line throws `SyntaxError` and silently drops the whole fragment — the reply loses words, sometimes an entire sentence, and it looks like a model bug.

**Fix.** An incremental reader that keeps three pieces of state:

- `buffer` — the unwritten tail of the current chunk (split on newlines, last line kept)
- `brokenJsonBuffer` — a fragment that failed to parse, force-prepended to the next line
- `TextDecoder('utf-8', {fatal: false})` — a multi-byte character split across chunks must not throw

Two guards make it safe in production: a fragment larger than 50 KB is discarded (prevents unbounded growth on a corrupt stream), and the buffer is flushed once more after `done`, because the final event often arrives without a trailing newline.

### 2.2 Full re-render on every token

**Problem.** Re-parsing Markdown and replacing `innerHTML` on every streamed token burns CPU, restarts CSS animations, and makes `<details>` blocks flicker.

**Fix.** A render loop that redraws only when **120 ms elapsed OR 80 new characters accumulated**, while the first frame and the final frame always render immediately. During streaming, the thinking panel's transitions are pinned to `none` (a full re-render replays entry animations and reads as jitter); the final frame restores them, so the collapse animation still works afterwards.

### 2.3 Syntax highlighting blocks the main thread

**Problem.** A 300-line code block highlighted with `hljs.highlightAuto` freezes scrolling on a mid-range phone.

**Fix.** Highlighting runs in a **Web Worker created from a `Blob`** — no extra file, which matters when the whole app is one file. The worker lazily `importScripts` the highlighter using a base URL derived from `location`, resolved separately for `file://` and for sub-path hosting. If the worker fails to construct or throws, the code falls back to main-thread highlighting for that block instead of leaving it unhighlighted.

### 2.4 Chinese/Japanese text gets shredded by hard wraps

**Problem.** Models emit CJK text with hard newlines every ~40 characters. Markdown turns each newline into a line break, so a paragraph arrives as 6 ragged lines.

**Fix.** `normalizeCjkSoftWraps()` runs before `marked.parse` and merges a line into the previous one **only if** all of these hold: the line is not a Markdown block boundary (fence, heading, list, quote, table, rule, HTML tag), no trailing double-space or `<br>`, the join is CJK-to-CJK, and — when blank lines intervened — the previous line did not end in sentence punctuation. Code fences are never joined. This is deliberately conservative: a wrong join is worse than a stray line break.

### 2.5 `<think>` blocks break the DOM

**Problem.** Reasoning models emit `<think>…</think>`. If you let the browser parse it, the DOM normaliser rewrites the tag, moves text nodes, and the extracted reasoning no longer matches what the model produced. During streaming the closing tag has not arrived yet.

**Fix.** The block is processed on the **HTML string** before sanitisation: closed pairs are extracted with a regex that tolerates entity-encoded `&lt;think&gt;` and `<p>` wrapping; an unclosed tag is treated as "still thinking" and rendered with a spinner; a completed block gets a sparkle icon and can be collapsed. The result is then passed through `DOMPurify.sanitize` with an explicit allowlist (`details`, `summary`, `svg`, `path` plus the attributes they need) — reasoning text is untrusted input like any other.

### 2.6 Images eat the phone

**Problem.** A chat with 40 generated images killed the tab. Base64 images are 1.33× their binary size and the GC will not reclaim them while a DOM node references them.

**Fix.** Four layers:

1. **LRU cache** capped at 20 entries *and* ~60 MB estimated bytes (decoded from string length, so eviction is byte-aware rather than count-only).
2. **Canvas downscale before caching** — images are re-encoded at a bounded size, keeping single entries under ~5 MB while staying legible.
3. **Lazy load** via `IntersectionObserver`, with `data:`/`blob:` sources loaded immediately (they are already local).
4. **Retry with backoff** `[1s, 2s, 3s]` per image, plus `preconnect` / `dns-prefetch` for a new image host so the first paint is not a cold TLS handshake. Dead URLs get an inline SVG placeholder instead of a broken-image icon.

Blob URLs are explicitly revoked when a modal closes; otherwise a long session leaks the whole gallery.

### 2.7 Storage has two very different shapes

**Problem.** Config is tiny and synchronous; attachments and images are large and asynchronous. Putting both in localStorage overflows the 5 MB quota; putting both in IndexedDB makes startup async and janky.

**Fix.** Split by size and lifetime: `localStorage` for config, provider list, model overrides and the current session pointer; **IndexedDB for assets and message bodies**. Deleting a conversation also deletes its orphaned asset keys — without that, deleted chats keep their images on disk forever, which is the kind of leak that only shows up months later.

### 2.8 Web search without an API key

**Problem.** A chat client that cannot look anything up is limited, but shipping an API key in a public repo is not an option.

**Fix.** Search goes through a **public, key-free MCP endpoint** (Parallel), called from the browser with CORS. Two design decisions matter more than the transport:

- **The model decides whether to search.** A cheap side request (temperature 0, `max_tokens` 100) is asked for a strict JSON contract `{"need": bool, "query": string, "count": int}`, fed with the last 3 turns of the conversation. Non-JSON answers fall back to a `yes/no` heuristic. Result count is clamped to 1–100 and to the user's setting.
- **Search results are never persisted.** They are appended to a temporary system message for that one request, so the stored history stays clean and replaying a conversation does not silently re-use stale search data.

One empirical fix lives here: the judge request **disables thinking for DeepSeek-family models**, because a long reasoning block was truncating the JSON verdict (observed on 2026-08-21).

### 2.9 Settings drift across upgrades

**Problem.** Existing users keep their localStorage config. A new release that adds a preset provider or a max-token rule never reaches them, and "the feature exists but only for fresh installs" is a miserable bug class.

**Fix.** Seeding is idempotent and version-tolerant: on load, missing presets and rules are appended rather than overwriting the whole object. Model matching is **normalised** (`spaces` and `hyphens` collapsed) so a rule for `deepseek v4 flash` still matches `deepseek-v4-flash-vision-exp` — model names are not a stable identifier and should never be compared literally.

### 2.10 Small but visible papercuts

| Symptom | Fix |
|:---|:---|
| White flash, then content, then a second flash on first paint | A double session load was removed; the session is loaded once after a 200 ms database warm-up |
| Growing textarea covers the conversation | Height is compared after auto-resize; when it actually changed, the view is scrolled to the bottom |
| Reply dies on a weak mobile network | Automatic retry kept, forced timeout removed |
| Long-press to favorite is impossible with a mouse | Both pointer and touch paths are wired |
| "Copy" button fails on some Android WebViews | Clipboard API with a `execCommand` fallback |
| Reopening the app shows a stale model name | Provider capabilities are probed in the background and the cached label is refreshed |

### 2.11 Optional access lock

The settings panel (and favorites) can be gated by a passphrase. It is a **convenience lock, not a security boundary** — it is client-side, XOR-obfuscated and stored in localStorage, and anyone with devtools can bypass it. It exists to stop shoulder-surfing on a shared phone, and is documented as such.

---

## 3. Module map

| Module | Lines | Responsibility |
|:---|---:|:---|
| Streaming layer | ~70 | SSE reader, fragment reassembly, abort control |
| Render pipeline | ~400 | throttle loop, CJK normalisation, `think` extraction, sanitisation, highlight dispatch |
| Conversations | ~700 | IndexedDB sessions/messages, favourites, migration, orphan cleanup |
| Providers | ~350 | multi-endpoint config, capability probe, model normalisation, token caps |
| Attachments | ~250 | type sniffing, image downscale, PDF/text handling, preview cards |
| Web search | ~250 | decision call, MCP transport, citation rendering, temporary injection |
| Gist sync | ~230 | encrypted payload upload/download, conflict overwrite |
| Image pipeline | ~300 | LRU cache, lazy load, retry, viewer with clamped pan/zoom |
| Export | ~160 | conversation → PNG via html2canvas, canvas release |

---

## 4. Trade-offs

Stated honestly, because they are the price of the constraints:

- **No bundler** means no dead-code elimination — the release file carries the whole Tailwind Play build (~400 KB) whether a given screen uses it or not.
- **Tailwind Play compiles in the browser.** It is a deliberate trade: one file, no build, at the cost of a few ms of startup JIT.
- **Single-file source** makes code review harder than a modular repo; the module map above exists to compensate.
- **No automated tests.** Verification is a manual matrix: iOS Safari, Android Chrome, desktop Chrome/Edge, `file://` and hosted, weak network simulated in devtools. This is the weakest part of the project and the first thing worth changing.
- **`localStorage` config is not encrypted.** API keys sit in the browser profile. Acceptable for a single-user local tool, not acceptable if this ever becomes multi-user.

---

## 中文摘要

<details>
<summary>展开中文（点击展开）</summary>

这个项目是单文件、零构建的移动端 AI 聊天客户端，5,814 行、248 个函数，全部依赖内联。真正花时间的地方不是界面，而是这些坑：

1. **流式 JSON 被 TCP 截断** —— 增量读取 + 残缺片段拼接 + `fatal:false` 解码 + 50KB 溢出保护 + 尾部残留冲刷，杜绝丢字。
2. **每个 token 重绘** —— 120ms / 80 字符节流，首帧与结束帧立即渲染；流式期间压制动画避免抖动。
3. **代码高亮卡主线程** —— 用 Blob 创建 Web Worker，按 `file://` 与子路径分别解析 base URL，失败自动回落主线程。
4. **中文被硬换行切碎** —— 解析前做 CJK 软换行合并，只在非 Markdown 块边界、非标点结尾、非代码块内合并。
5. **`<think>` 解析错位** —— 在 HTML 字符串层处理，兼容实体编码与未闭合标签，最后统一走 DOMPurify 白名单。
6. **图片把内存吃爆** —— LRU（20 张 / 约 60MB）、缓存前 canvas 降采样、IntersectionObserver 懒加载、指数退避重试、preconnect 预热、blob URL 主动释放。
7. **存储分层** —— 配置走 localStorage，素材走 IndexedDB，删对话连带清理孤儿数据。
8. **免 key 联网搜索** —— 走公开 MCP 端点；先让模型用严格 JSON 判断是否需要搜索，结果只临时注入 system，不落库；DeepSeek 系判断请求禁用思考（实测会被长推理截断）。
9. **升级兼容** —— 预置线路与规则幂等补种；模型名归一化匹配（忽略连字符/空格），不做字面比较。
10. **首屏闪烁** —— 去掉双重加载，等 200ms 数据库就绪后一次性加载。

**取舍**：无打包器所以没有 tree-shaking；Tailwind 在浏览器端编译；单文件不利于代码评审；**没有自动化测试**（目前靠真机手工矩阵），这是项目最弱的一环。

</details>
