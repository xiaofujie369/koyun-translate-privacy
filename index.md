# Koyun Translate 隐私说明 / Privacy policy

**更新日期 / Last updated：2026-12-19**

[简体中文](#简体中文) · [English](#english)

## 简体中文

Koyun Translate 是一个浏览器网页翻译插件。本说明介绍插件如何处理数据。

### 没有账号、没有统计、没有我们的服务器

- 插件不需要注册或登录，不含任何统计、广告追踪或遥测代码。
- 插件本身不运营任何翻译服务器，也不收集你的浏览记录或翻译记录。

### 两种翻译方式

| 方式 | 网页文字去哪里 |
| --- | --- |
| **浏览器本地翻译**（默认，免费） | 由浏览器自带的本地模型（Chrome / Edge 的 Translator API）在你的电脑上完成，**网页文字不会发到网络**。语言包由浏览器自己下载和管理。 |
| **AI 精翻**（可选） | 只有在你添加了 AI 引擎（例如 Koyun AI，或其他兼容 OpenAI / Anthropic 的服务）并填入自己的 Key 后才会启用。翻译所需的文字会从你的浏览器**直接发送到你选择的服务**，对方会收到请求内容和 IP 等常规连接信息，其保存和处理方式由该服务自己的条款决定。 |

添加 AI 引擎后，同一段文字会**同时**交给本地翻译（先显示草稿）和你选择的 AI 服务（结果到达后替换草稿）；也就是说，此时网页文字会发送到该 AI 服务。只想在本机处理时，把默认引擎设为“浏览器本地翻译”或删除 AI 引擎即可。

语言包第一次使用时由浏览器从其厂商（Google / Microsoft）的服务器下载，这一过程由浏览器负责，只涉及语言对，不包含网页文字。Firefox 没有可供插件调用的本地翻译接口，在 Firefox 上只能使用 AI 精翻。

源语言的自动识别由插件内置的 Rust 模块离线完成，不联网。

会被处理的内容：你要求翻译（或网站规则设为“总是翻译”）的网页文字、划词选中的文字、开启字幕翻译后的视频字幕、触发输入框翻译时的草稿。可选的“整页上下文”功能（默认关闭）会把页面前约 8000 字发给 AI 服务用于生成概要。

### 本地保存的数据

- **设置和 Key**：保存在浏览器本地存储（`chrome.storage.local`），不使用浏览器同步。Key 只在请求你配置的服务时用于身份验证，不会显示给网页。
- **翻译缓存**：译文保存在本地 IndexedDB，默认 30 天过期，可在“设置 → 缓存”中调整或清空。
- **备份导出**：导出的 JSON 文件默认不包含 Key、自定义请求头，以及地址中的查询参数；插件不会上传这个文件。

### 浏览器权限

| 权限 | 用途 |
| --- | --- |
| `storage` | 在本地保存设置和 Key |
| `contextMenus` | 右键菜单里的“翻译此页” |
| `alarms` | 每天清理一次过期缓存 |
| `offscreen`（Chrome / Edge） | 在插件自己的后台页面里运行浏览器本地翻译（该接口只能在页面中调用） |
| 访问所有网站 | 在网页上显示译文，以及连接你配置的翻译服务 |

### 你可以做的

随时删除或更换 Key、调整网站规则、关闭缓存或清空缓存、停用或卸载插件。已经发给 AI 服务的请求，按该服务的规定处理。

### 联系

Koyun AI：<https://gpt.koyun520.com/home>。本插件基于开源项目 [Interline](https://github.com/eigenlux-ai/interline-translator)（MIT 许可）开发。

## English

Koyun Translate is a browser extension that translates web pages. This policy describes how it handles data.

**No account, no analytics, no servers of ours.** No sign-in is required. The extension contains no analytics, advertising trackers or telemetry, and it runs no translation server and collects no browsing or translation history.

**Two ways to translate.**

- **On-device translation** (default, free): the browser's built-in model (Chrome / Edge Translator API) translates on your computer; **page text is not sent over the network**. The browser downloads and manages the language packs.
- **AI translation** (optional): used only after you add an AI engine (such as Koyun AI or any OpenAI/Anthropic-compatible service) with your own key. The text to translate is sent **directly from your browser to the service you chose**, which receives the request content and ordinary connection data such as your IP address under its own terms.

Once an AI engine is added, the same text goes **in parallel** to the on-device translator (a draft shown first) and to the AI service you chose (its result replaces the draft) — so page text is then sent to that service. To keep everything on your device, make "On-device translation" the default engine or remove the AI engine.

Language packs are downloaded by the browser from its vendor (Google / Microsoft) on first use; that request names only the language pair, never page text. Firefox exposes no on-device translator to extensions, so on Firefox only AI translation is available.

Source-language identification runs offline in the bundled Rust module.

**Processed content:** page text you ask to translate (or a site rule set to "always translate"), selected text, video captions when subtitle translation is on, and input drafts when you trigger input translation. Optional whole-page context (off by default) sends up to about the first 8,000 characters of the page to the AI service.

**Stored locally:** settings and keys in `chrome.storage.local` (no browser sync; keys are used only to authenticate requests to your configured service and are never exposed to web pages); translation cache in IndexedDB (30-day default lifetime, adjustable or clearable under Settings → Cache); exported backups exclude keys and custom headers by default and are never uploaded.

**Permissions:** `storage` (settings), `contextMenus` (right-click menu), `alarms` (daily cache cleanup), `offscreen` on Chrome/Edge (runs the browser's on-device translator, which is only available to pages), and access to all sites (show translations on pages and reach your configured service).

**Your controls:** remove or change keys, edit site rules, clear or disable the cache, disable or uninstall the extension at any time.

**Contact:** Koyun AI — <https://gpt.koyun520.com/home>. Based on the open-source project [Interline](https://github.com/eigenlux-ai/interline-translator) (MIT).
