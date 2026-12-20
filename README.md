<div align="center">

# 🥭 Mango for Android — Official Release Distribution

**Fast, affordable, multi-platform AI manga & webtoon translator with a built-in GeckoView 153 manga browser.**

[![Latest Release](https://img.shields.io/github/v/release/Mistsink/mango-android-releases?color=F58B1D&label=Latest%20APK&style=flat-square)](https://github.com/Mistsink/mango-android-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Android-12%2B%20arm64-7FA95E?style=flat-square&logo=android&logoColor=white)](https://mangaot.top/android)
[![APK Size](https://img.shields.io/badge/APK%20Size-~92%20MB-2C1A12?style=flat-square)](https://github.com/Mistsink/mango-android-releases/releases/latest)
[![Chrome Web Store](https://img.shields.io/badge/Chrome-Extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/mangatranslator/miinkhcmnpollnoaonnbkbmnpjpbgfcc)
[![Firefox Add-on](https://img.shields.io/badge/Firefox-Add--on-FF7139?style=flat-square&logo=firefox&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/mangaot/)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/QyaNGXZ9Sr)

[Official Website](https://mangaot.top) · [Android Download Page](https://mangaot.top/android) · [Download Latest APK](https://github.com/Mistsink/mango-android-releases/releases/latest) · [iOS Waitlist](https://mangaot.top/ios-waitlist)

**Language:** [English](#english) | [简体中文](#简体中文)

</div>

---

<a id="english"></a>

## English

This is the official public release repository for **Mango Android** (`https://mangaot.top`), hosting signed release APKs and powering the app's built-in auto-updater.

**Mango** (**Mango — AI Manga Translator** / **Mango 漫画翻译**) is a neutral, general-purpose AI manga and webtoon translation tool for everyday readers and language learners—built around four principles: **Affordable · Multi-Platform · Fast · Effortless**.

### ✨ Key Features (Android `v0.2.5`)

- **Built-in GeckoView 153 Manga Browser:** Read web comics cleanly without fragile third-party browser forks or screen-overlay hacks.
- **Viewport-Priority Continuous Auto-Translation:** Translates panels currently on your screen first as you scroll, keeping reading smooth and natural.
- **Fast, Art-Respecting Translation Pipeline:**
  - **~0.7–1.8s** server processing for standard manga pages; **~2.4s** for **12,000px+ long Korean webtoons**.
  - Preserves speech bubbles, vertical Japanese typography, fonts/colors, and original artwork.
  - Intentionally **protects complex hand-drawn SFX and stylized art text** instead of smudging them.
- **Built-in WASM Adblock:** Runs **EasyList + EasyList China** natively inside the engine for distraction-free reading.
- **Per-Site Language & Toggle Memory:** Automatically remembers your preferred target language and auto-translate toggle for each site.
- **12-Hour Anti-Kill Translated Page Disk Cache:** Even if Android kills Mango in the background while you reply to messages, already translated pages reload locally from disk for 12 hours—**never re-charging your credits**.
- **Local CBZ / ZIP / PDF Reader:** Open and translate your own DRM-free local comic archives directly inside Mango.
- **9 Target Languages:** Translates from Japanese, Korean, English, and more into **Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Spanish, French, Portuguese, and Italian**.
- **In-App Auto-Updater:** Receives signed updates directly from this repository so you can upgrade cleanly in place.

### 📥 Download & Install

| Requirement | Specification |
| :--- | :--- |
| **Latest Release** | `v0.2.5` (see [Releases](https://github.com/Mistsink/mango-android-releases/releases/latest) for newest tag) |
| **OS Requirement** | Android 12 or newer (API 31+) |
| **CPU Architecture** | 64-bit `arm64-v8a` |
| **APK Size** | ~92 MB (signed, R8-minified direct-distribution build) |

**Installation Steps:**
1. Download the latest `.apk` from **[GitHub Releases](https://github.com/Mistsink/mango-android-releases/releases/latest)** or **[mangaot.top/android](https://mangaot.top/android)**.
2. Tap the downloaded APK file. If prompted by Android, enable *"Install unknown apps"* for your browser or file manager.
3. Open **Mango**, sign in to claim your **free trial credits** (synced with desktop extensions), and start reading.
4. Future releases will notify you inside the app via the built-in auto-updater.

### 🌐 Multi-Platform Ecosystem & Synced Pricing

Your account, passes, and credit balance sync automatically across all platforms:

| Platform | Status | Link |
| :--- | :--- | :--- |
| **Google Chrome / Chromium** | Live | [Chrome Web Store](https://chromewebstore.google.com/detail/mangatranslator/miinkhcmnpollnoaonnbkbmnpjpbgfcc) |
| **Mozilla Firefox** | Live | [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/mangaot/) |
| **Android (Native App)** | Live (`v0.2.5`, ~92 MB) | [mangaot.top/android](https://mangaot.top/android) · [GitHub Releases](https://github.com/Mistsink/mango-android-releases/releases/latest) |
| **iOS (Native App)** | In Development | [Join iOS Waitlist](https://mangaot.top/ios-waitlist) |

**Pricing (Synced Across Chrome, Firefox & Android):**
- **Free Trial:** Starter credits included on signup. Credits are deducted per successfully translated image; **failed or blank images are never billed**.
- **Weekly Pass:** `$1.69` / `¥9.9` (7 days, 300 credits)
- **Monthly Pass (Popular):** `$4.99` / `¥29.9` (30 days, 1,500 credits)
- **Pro Monthly Pass:** `$7.99` / `¥49.9` (30 days, 3,000 credits)
- **Lifetime Credits (Never Expire):** `$3.39` / `¥19.9` (500 credits)

### 🔒 Privacy, Security & Compliance

- **Official Signed Release Builds:** Every APK published here is a non-debuggable, R8-minified release build signed consistently for clean in-place upgrades.
- **Minimal Permissions:** Unneeded manifest permissions (such as unused notification, high-sampling-rate sensor, and audio-settings hooks) are stripped from release builds.
- **Neutral Utility Positioning:** Mango is a general-purpose comic translation tool for personal reading and language learning. It does not host comics, bundle third-party content catalogs, or bypass DRM/paywalls.

### ❓ FAQ

<details>
<summary><strong>Why is the APK ~92 MB?</strong></summary>

Mango embeds a full **GeckoView 153** rendering engine plus a Rust/WASM EasyList adblock runtime so you get native image capture, clean in-place panel replacement, and ad-free reading without relying on broken mobile browser workarounds. Release packaging uses R8 shrinking plus native library and DEX compression to keep the direct-download APK compact (~92 MB).
</details>

<details>
<summary><strong>Will I get charged again if Android closes Mango in the background?</strong></summary>

No. Mango writes translated pages into a **12-hour anti-kill local disk cache**. Reopening your chapter within 12 hours restores the translated pages instantly without re-billing credits.
</details>

<details>
<summary><strong>Do my desktop Chrome/Firefox credits work on Android?</strong></summary>

Yes. Sign in with the same Mango account and your passes and lifetime credits sync automatically across Chrome, Firefox, and Android.
</details>

### 💬 Community & Support

- **Discord:** [discord.gg/QyaNGXZ9Sr](https://discord.gg/QyaNGXZ9Sr)
- **QQ Group:** [Join QQ Group](https://qm.qq.com/q/HgkDI91wIg)
- **Email:** `fireworkhy@gmail.com`

---

<a id="简体中文"></a>

## 简体中文

本仓库是 **Mango 漫画翻译 Android 版**（`https://mangaot.top`）的官方公开分发仓库，用于托管正式签名 APK 并为客户端内置自动更新器提供更新源。

**Mango 漫画翻译** 是一款中立、通用的 AI 漫画与条漫翻译工具，服务于个人日常追漫与日韩外语学习，围绕四大核心体验打造：**便宜 · 多端 · 快 · 好用省心**。

### ✨ 核心亮点（Android `v0.2.5`）

- **内置 GeckoView 153 漫画浏览器：** 告别容易闪退的第三方魔改浏览器与错位的截屏悬浮球，原生原图级精准替换。
- **视口优先连续自动翻译：** 边滑边译，优先翻译当前屏幕可见画面，阅读节奏丝滑不断档。
- **极速且尊重原画的翻译管线：**
  - 常规漫画单页服务端处理约 **0.7–1.8 秒**，**12,000px+ 超长韩漫条漫约 2.4 秒**。
  - 保留原对话气泡、日漫竖排排版、字体颜色与原画底图。
  - **主动保护复杂手绘拟声词（SFX）与艺术字**，不为了硬译而把画面涂糊。
- **内置 WASM 广告拦截：** 引擎级运行 **EasyList + EasyList China**，清爽沉浸无弹窗打扰。
- **分站点记忆偏好：** 自动记住每个常用站点的目标语言与自动翻译开关，下次打开直接看。
- **12 小时防杀后台磁盘缓存：** 中途切去回微信即使被系统杀后台，12 小时内重进依然直接读取本地已译缓存，**绝不二次扣点**。
- **本地 CBZ / ZIP / PDF 漫画阅读器：** 离线翻看自己的本地漫画压缩包或按需原位翻译，一个 App 全搞定。
- **支持 9 种目标语言：** 支持从日语、韩语、英语等译为 **简体中文、繁体中文、英语、日语、韩语、西班牙语、法语、葡萄牙语、意大利语**。
- **应用内自动更新：** 直接对接本仓库正式发布源，有新版时应用内一键原地升级。

### 📥 下载与安装

| 项目 | 说明 |
| :--- | :--- |
| **当前版本** | `v0.2.5`（最新版本请以 [Releases](https://github.com/Mistsink/mango-android-releases/releases/latest) 为准） |
| **系统要求** | Android 12 及以上（API 31+） |
| **处理器架构** | 64 位 `arm64-v8a` |
| **安装包大小** | 约 92 MB（正式签名、R8 精简压缩包） |

**安装步骤：**
1. 前往 **[GitHub Releases](https://github.com/Mistsink/mango-android-releases/releases/latest)** 或官网 **[mangaot.top/android](https://mangaot.top/android)** 下载最新 `.apk` 安装包。
2. 点击安装包完成安装；若安卓系统提示权限，允许当前浏览器或文件管理器安装未知来源应用即可。
3. 打开 **Mango** 登录账号领取**免费试用额度**（与电脑端扩展额度互通），即可开始阅读。
4. 后续有新版本时，可直接在应用内通过内置更新器升级。

### 🌐 全端支持与同步定价

同一账号下的周期卡与永久点数在 Chrome、Firefox、Android 之间实时同步：

| 平台 | 状态 | 获取方式 |
| :--- | :--- | :--- |
| **Chrome / Chromium 浏览器** | 已上线 | [Chrome 应用商店](https://chromewebstore.google.com/detail/mangatranslator/miinkhcmnpollnoaonnbkbmnpjpbgfcc) |
| **Firefox 浏览器** | 已上线 | [Firefox 附加组件商店](https://addons.mozilla.org/en-US/firefox/addon/mangaot/) |
| **Android 原生客户端** | 已上线（`v0.2.5`，约 92 MB） | [mangaot.top/android](https://mangaot.top/android) · [GitHub Releases](https://github.com/Mistsink/mango-android-releases/releases/latest) |
| **iOS 原生客户端** | 开发中 | [加入 iOS 候补名单](https://mangaot.top/ios-waitlist) |

**透明定价（Chrome / Firefox / Android 全端通用）：**
- **注册试用：** 新注册即赠免费试用额度；按实际翻译成功图片扣点，**失败图或空白图不扣费**。
- **周卡：** `¥9.9` / `$1.69`（7 天有效，300 点）
- **月卡（最受欢迎）：** `¥29.9` / `$4.99`（30 天有效，1,500 点）
- **Pro 月卡：** `¥49.9` / `$7.99`（30 天有效，3,000 点）
- **永久点数包（永不过期）：** `¥19.9` / `$3.39`（500 点）

### 🔒 隐私、安全与合规说明

- **正式签名包：** 本仓库发布的均为关闭调试开关（`debuggable=false`）、经过 R8 精简的正式签名版本，支持无缝覆盖升级。
- **克制权限清单：** 已剔除多余的权限声明（如未使用的通知、高采样率传感器及音频设置修改权限）。
- **中立工具定位：** Mango 仅作为通用漫画图片翻译与本地阅读工具，不托管漫画内容、不内置任何资源源，也不提供绕过 DRM 或付费墙的功能。

### ❓ 常见问题

<details>
<summary><strong>为什么安装包大约有 92 MB？</strong></summary>

Mango 内置了完整的 **GeckoView 153** 浏览器渲染引擎与 Rust/WASM 广告拦截内核，从而实现原图级捕获、精准原位替换与原生去广告，而不依赖粗糙的截屏悬浮窗。正式版已通过 R8 代码精简及原生库/DEX 压缩大幅瘦身，将安装包控制在约 92 MB。
</details>

<details>
<summary><strong>切到后台被手机杀了，回来会重新翻译再扣一次费吗？</strong></summary>

不会。Mango 内置了 **12 小时防杀后台已译页磁盘缓存**，12 小时内重回阅读页直接从本地恢复已译画面，不会重复请求服务端或二次扣点。
</details>

<details>
<summary><strong>电脑插件买的卡或永久点数，安卓端能直接用吗？</strong></summary>

可以。登录同一个 Mango 账号即可在 Chrome、Firefox 与 Android 端无缝共享卡密与点数余额。
</details>

### 💬 社区与联系我们

- **QQ 交流群：** [点击加入 QQ 群](https://qm.qq.com/q/HgkDI91wIg)
- **Discord：** [discord.gg/QyaNGXZ9Sr](https://discord.gg/QyaNGXZ9Sr)
- **联系邮箱：** `fireworkhy@gmail.com`
