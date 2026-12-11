# BiliPlus · B 站加大杯

<div align="center">
  <img src="logo.png" alt="BiliPlus" width="96" height="96" />
  <p>为细节控准备的 bilibili.com 增强扩展 · Manifest V3</p>
</div>

> **这是一个衍生版本（fork）。** 上游项目是 [0xlau/biliplus](https://github.com/0xlau/biliplus)，本项目在其源码基础上修改，主要用于验证并落地 [issue #231](https://github.com/0xlau/biliplus/issues/231) 提出的开关拆分。与上游的差异见[相对上游的改动](#相对上游的改动)。
>
> English documentation: [README.en.md](README.en.md)

<div align="center">
  <img src="img/screenshot.png" alt="BiliPlus 截图" width="720" />
</div>

## 功能

### 首页

- **首页清爽模式**：移除顶部大屏，自动补齐推荐网格留下的空位，并校正「加载更多」锚点，让下一批推荐正常加载。
- **「换一换」历史**：支持回退推荐批次；开启后可在首页按 `R` 换一批（输入文字时不会触发）。
- **过滤直播推荐**：过滤首页与视频侧栏中的直播推荐卡片，后续视频自然补位；不影响进入直播间。
- **移除广告卡片**：隐藏首页广告推荐，同样让后续内容自然补位。
- **拒绝信息茧房模式**：推荐、相关视频、热门排行和视频搜索列表请求不再携带 Cookie；播放、互动与账号请求仍保持登录状态。

### 播放与直播

- **增强倍速控制**：B 站原生样式的数字输入，支持滚轮与 `-` / `+` 快捷键，双击恢复 `1.0×`。
- **记住上次倍速**：切换分 P、合集、连播或打开新视频后自动恢复设定值。
- **自动进入宽屏**：打开视频后使用网页宽屏，不进入浏览器全屏。
- **连播行为**：按场景决定视频结束后是否继续播放。
- **自动打开字幕**：检测到字幕后自动开启，切换分 P 也会重新应用。
- **收起直播间侧栏**（本仓库新增）：进入直播间时收起右侧弹幕与互动栏，播放器占满宽度；与首页的直播过滤完全独立，可单独开关。
- **显示正在观看人数**：在视频封面展示当前观看人数（会增加接口请求，仅在需要时开启）。
- **视频封面 AI 总结**：悬停视频卡片时，借助当前 B 站登录态读取内容摘要。

### 搜索

- **搜索净化与增强历史**：隐藏热榜与灰色热词，保留搜索联想，并扩展本地搜索历史；历史仅保存在当前浏览器中，可随时在搜索框内清空。

### 其他工具

- **隐藏指定用户评论**：按用户 ID 屏蔽某个用户的全部评论。
- **还原失效视频的封面和标题**：按需查询 biliplus / jijidown 归档，仅发送 av 号；首次开启会请求访问这两个站点的权限。
- **评论图片预览修复**：修复 B 站评论图片预览无法用 `Esc` 退出的问题（全局补丁，无独立开关）。
- **完整设置页 + 精简弹窗**：工具栏弹窗快速开关模块，完整配置集中在设置页。

## 相对上游的改动

对应 [issue #231](https://github.com/0xlau/biliplus/issues/231)：把原本绑在一起的「隐藏直播内容」拆成两个独立开关。

- 原先开启「隐藏直播内容」会同时过滤首页直播卡片并强制收起直播间右侧弹幕/互动栏，导致看直播时弹幕与互动也一起消失。
- 现在 `hide-live-content` 只负责首页与视频侧栏的直播推荐卡片过滤；直播间侧栏的收起规则迁移到新属性 `biliplus-collapse-live-sidebar`，由设置页「播放更顺手」分组下的「收起直播间侧栏」单独控制（默认关闭）。
- **升级提示**：如果你之前依赖旧开关自动收起直播间侧栏，升级后需要到设置页手动打开「收起直播间侧栏」；首页的直播卡片过滤保持不变。

涉及文件：`css/home-content-filter.css`、`scripts/home-content-filter.js`、`settings/settings.html`、`settings/js/popup.js`、`tests/manifest-settings.test.js`、`tests/browser-home-controls.html`、`tests/live-extension.e2e.cjs` 以及本 README。

## 安装

扩展没有构建步骤：发布包就是源码目录的压缩，解压后即可加载。Chrome/Edge 不支持把 zip 直接拖进扩展页安装，必须先解压。

### 从 Release 安装（普通用户）

1. 打开本仓库的 **Releases** 页面，下载最新版本的 `biliplus.zip`。
2. 解压到一个固定目录（例如 `D:\biliplus`）。解压后该目录应当直接包含 `manifest.json`，而不是再套一层文件夹。
3. 打开扩展管理页：
   - Chrome：`chrome://extensions`
   - Edge：`edge://extensions`
4. 打开右上角「开发者模式」。
5. 点击「加载已解压的扩展程序」，选择第 2 步解压出来的目录。
6. 打开 bilibili.com；扩展图标会出现在工具栏，点击可打开弹窗。

升级时：下载新版本 zip，解压覆盖同一个目录，然后在扩展管理页点该扩展的「重新加载」按钮。请保留这个解压目录，Chrome 会直接从该目录读取扩展文件。

> 如果 Releases 里暂时还没有可用安装包，可以按下面的「从源码加载」直接加载仓库目录，或先自行执行打包命令生成 zip。

### 从源码加载（开发调试）

1. 克隆或下载本仓库源码。
2. 打开扩展管理页并开启「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择仓库根目录（包含 `manifest.json` 的那一层）。
4. 修改源码后，在扩展管理页点「重新加载」即可生效，无需构建。

### 打包为 zip

用于分发或归档：

```sh
# Linux / macOS
make zip

# Windows
make.bat
```

生成的 `biliplus.zip` 根目录直接是 `manifest.json`、`css/`、`scripts/`、`settings/` 与 `logo.png`，不含测试文件；上传 GitHub Release 或 Chrome Web Store 都用这个包，不要解压后再打包成带外层文件夹的压缩包。

### 在线商店版本

Chrome / Edge / Firefox 商店中的版本由上游维护，发布节奏与功能可能与此仓库不同：

- [Chrome Web Store](https://chrome.google.com/webstore/detail/liddcdcjkpeaiblhebgihpmcaknpgbgk)
- [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ngkocakjkiflceafceddcmiolmdmmpcf)
- [Firefox Add-ons](https://addons.mozilla.org/zh-CN/firefox/addon/biliplus-bilibili-%E5%8A%A0%E5%A4%A7%E6%9D%AF-%E7%BB%86%E8%8A%82%E4%BB%8E%E5%A4%A7%E6%9D%AF%E5%81%9A%E8%B5%B7)

## 设置说明

设置页分为四组：

- **首页更干净**：首页清爽模式、过滤直播推荐、移除广告卡片、「换一换」历史、拒绝信息茧房模式。
- **播放更顺手**：增强倍速、记住倍速、自动宽屏、收起直播间侧栏、连播行为、自动字幕。
- **搜索只留有用信息**：搜索净化、本地搜索历史数量。
- **其他工具**：AI 总结、还原失效视频、观看人数、隐藏指定用户评论。

顶部的「BiliPlus 总开关」关闭后会保留配置，但暂停所有增强功能。所有设置保存在浏览器同步存储中。

## 开发

### 环境

- Node.js 22+（测试只用到内置 `node:test`，无需安装依赖）
- 支持 Manifest V3 的 Chromium 系浏览器（Chrome / Edge 111+）

### 目录结构

```text
.
├── manifest.json          # MV3 清单，直接引用源码，无构建
├── css/                   # 各功能样式
├── scripts/
│   ├── background/        # service worker
│   ├── common/            # 共享工具与 B 站 API 封装
│   └── *.js               # 各功能内容脚本
├── settings/              # 弹窗、设置页与设置逻辑
├── tests/                 # 单元测试、浏览器测试页与 live e2e
├── docs/releasing.md      # 上游自动发布流程说明
├── makefile / make.bat    # 打包脚本
└── logo.png
```

### 运行测试

不依赖浏览器的单元测试：

```sh
node --test tests/*.test.js tests/*.test.cjs
```

浏览器行为测试页（真实 DOM 与扩展样式）：

```sh
# 在浏览器中直接打开，或在 Chrome 中无头运行
chrome --headless=new --disable-gpu --dump-dom \
  --virtual-time-budget=5000 tests/browser-home-controls.html
# 输出中 data-test-result="pass" 即通过
```

访问真实 bilibili 的端到端测试需要 Playwright 与本地 Chromium：

```sh
BILIPLUS_PLAYWRIGHT_MODULE=playwright \
BILIPLUS_CHROMIUM_EXECUTABLE=/path/to/chrome \
node tests/live-extension.e2e.cjs

# 失效视频还原功能的独立 e2e
BILIPLUS_PLAYWRIGHT_MODULE=playwright \
BILIPLUS_CHROMIUM_EXECUTABLE=/path/to/chrome \
node tests/invalid-video.live.e2e.cjs
```

### 发布流程

仓库保留了上游的 release-please 配置（`.github/workflows/release.yml`、`release-please-config.json`、`CHANGELOG.md`），提交信息遵循 Conventional Commits。注意该工作流绑定了上游仓库的 Google OIDC 与 Chrome Web Store publisher 凭据，**在 fork 中直接启用会失败**；如不需要自动发布，建议在 Actions 中禁用 `Release` 工作流，或参考 [docs/releasing.md](docs/releasing.md) 自行配置。

## 许可

本项目采用 [MIT License](LICENSE) 发布。

原始项目版权归 **Timothy Lau** 所有：`Copyright (c) 2024 Timothy Lau`。本仓库作为衍生版本保留原始版权声明，修改与分发同样遵循 MIT 条款。

## 反馈与贡献

- 上游功能建议与 Bug 反馈：<https://github.com/0xlau/biliplus/issues>
- 本仓库的改动与问题：欢迎在本仓库提交 Issue 或 Pull Request。
- 提交前建议先跑一遍上面的单元测试。

## 致谢

- [0xlau/biliplus](https://github.com/0xlau/biliplus)：本项目的上游与基础
- [bilibili](https://www.bilibili.com/)：本项目服务的目标网站
- [biliscope](https://github.com/gaogaotiantian/biliscope)
- [Chrome Extension Docs](https://developer.chrome.com/docs/extensions)
- [Remixicon](https://remixicon.com/)
