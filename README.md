<div align="center">

# GitHub 中文化插件（Firefox 扩展 · 个人修订版）

为 GitHub 界面添加中文支持，词库本地打包，不联网、不申请权限。

[安装](#安装) · [与上游的差异](#与上游的差异) · [已知限制](#已知限制) · [问题反馈](../../issues)

![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Firefox](https://img.shields.io/badge/Firefox-140%2B-orange)
![Android](https://img.shields.io/badge/Firefox%20Android-142%2B-green)

</div>

> [!IMPORTANT]
> 这是 [maboloshi/github-chinese](https://github.com/maboloshi/github-chinese) 的**个人分叉**，不是上游官方发行版。
> 词条修正与 Firefox 扩展封装由本仓库维护，上游更新不会自动合并；后续同步方式见 [与上游同步](#与上游同步)。

## 简介

本仓库在上游油猴脚本源码的基础上，额外提供了一份可直接安装的 **Firefox 扩展（Manifest V3）**，并增加了一层个人词库补丁，用于修正上游词库中译法不准、语序生硬或尚未覆盖的条目。

扩展的特点：

- 词库随扩展打包，**不请求任何远程资源**；
- 无后台脚本、无 `GM_*` API、不申请任何权限；
- 支持桌面 Firefox 与 Firefox for Android。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `firefox-extension/` | 本分叉新增的 Firefox 扩展，可直接载入或打包 |
| `main.user.js`、`locals.js` | 上游油猴脚本入口与词库源码（保留，便于同步上游） |
| `docs/`、`script/`、`test/`、`tools/`、`vscode-extension/` | 上游配套的文档与工具（保留） |
| `LICENSE` | GPL-3.0，上游原始许可证 |

`firefox-extension/locals.js` 是扩展打包时使用的词库快照；根目录的 `locals.js` 跟随上游 `gh-pages` 分支更新。两者会随上游演进产生差异，**扩展以自身目录内的副本为准**。

## 功能特性

- 中文化 GitHub 的菜单、按钮、标题、占位符与悬浮提示；
- 支持议题、拉取请求、通知、搜索、Copilot、个人主页等主要页面；
- 支持 Turbo 换页与 React 局部刷新后的增量翻译；
- 可翻译 `aria-label` 与由多个元素拼接而成的句子片段；
- 词条冲突时，以 `patch.js` 中的个人修正为准。

## 安装

### 1. Firefox 桌面版 / Firefox for Android（推荐）

AMO 安装地址：<https://addons.mozilla.org/zh-CN/firefox/addon/github-chinesization/>

- 桌面版要求 Firefox **140 及以上**；
- Android 版要求 Firefox **142 及以上**。

### 2. 手动加载（未签名，仅限调试）

1. 从 [Releases](../../releases/latest) 下载 `GitHub-Chinese-Firefox-*.zip` 并解压；
2. 打开 `about:debugging#/runtime/this-firefox`；
3. 点击「临时载入附加组件」，选择解压目录中的 `manifest.json`。

> 未签名的扩展无法在正式版 Firefox 中常规安装，普通用户请使用上面的 AMO 地址。

### 3. 手机浏览器（Via 等）

支持用户脚本的浏览器可直接导入 Releases 中的单文件脚本 `github-chinese-via.user.js`：

Via → 菜单 → 设置 → 脚本 → 从本地文件导入。

该单文件已包含词库、补丁与翻译逻辑，导入后无需其他配置。

## 与上游的差异

### 词条修正

完整清单见 [Releases 说明](../../releases/latest)，主要修正：

- **议题 / 拉取请求**：欢迎语「👋 想为 <repo> 做贡献吗？」；调整「请在提交议题之前阅读 贡献指南」语序；`Assignee` 统一为「负责人」；列表中的 `Open` 译为「未关闭」。
- **通知 Inbox**：空状态改为「大功告成！当前筛选下没有积压的通知了。」
- **搜索页**：补全侧边栏「高级 / 大小 / 已归档 / 资源类型 / AI 资源 / 技能 / MCP 服务器 / 插件 / 折叠侧边栏」。
- **Copilot**：修正二级菜单与主页组件文案，包括 Mode、Plan、Autopilot、Tool permissions、Compute 配额等。
- **其它**：`Unstar`、`Draft`、`MCP Registry`、`Secret protection` 等按钮与提示。

### 扩展封装

- 移除油猴的 `GM_*` 兼容层、远程翻译、设置面板与后台脚本；
- 词库本地打包，不依赖 `@require`；
- 翻译范围扩展到 `aria-label`、`title` 与单字符片段；
- 扩展 ID 与 AMO 上架版本一致，请勿重复打包安装，以免相互覆盖。

### 版本号

扩展版本（`manifest.json`）为 `1.9.4.9`，对应上游 `1.9.4` 发行版基线；上游 `main.user.js` 的 `@version` 为 `1.9.4.6-2026-11-29`。

## 目录结构

```text
.
├── firefox-extension/        # Firefox MV3 扩展（本分叉新增）
│   ├── manifest.json         # 扩展清单
│   ├── locals.js             # 词库快照（本地打包）
│   ├── patch.js              # 个人词库补丁层（优先级最高）
│   └── main.js               # 翻译逻辑（扩展版）
├── main.user.js              # 上游油猴脚本入口（保留）
├── locals.js                 # 上游词库源码（保留）
├── README.md                 # 本文件
├── LICENSE                   # GPL-3.0
└── docs/ script/ test/ tools/ vscode-extension/   # 上游配套（保留）
```

## 兼容范围

`github.com`、`skills.github.com`、`gist.github.com`、`education.github.com`、`www.githubstatus.com`

## 已知限制

- 手机版 GitHub 使用响应式布局，部分仅作用于桌面 DOM 的词条不会出现，移动端覆盖率低于桌面端。
- 词库为分叉维护，不会自动跟随上游更新；同步时以上游 `locals.js` + 本地 `patch.js` 覆盖为主。
- 未签名的 zip 不能直接在正式版 Firefox 中安装。
- 上游的部分功能（如项目描述机器翻译、脚本设置菜单）在扩展版中被移除，这是有意的精简。

## 与上游同步

```bash
git remote add upstream https://github.com/maboloshi/github-chinese.git
git fetch upstream gh-pages
git merge upstream/gh-pages
```

冲突通常集中在 `locals.js`。建议上游词库直接采用上游版本，个人修正继续保留在 `firefox-extension/patch.js`，这样每次同步只需处理少量冲突。

## 打包扩展

1. 将 `firefox-extension/` 内的 `manifest.json`、`locals.js`、`patch.js`、`main.js` **放在 zip 根目录**（不要带外层文件夹）；
2. 校验：`npx web-ext lint --source-dir firefox-extension`，应为 0 错误、0 警告；
3. 生成的 zip 可直接用于 AMO 上传或 `about:debugging` 临时加载。

## 许可与致谢

- 原项目：[maboloshi/github-chinese](https://github.com/maboloshi/github-chinese)
- 更早来源：[52cik/github-hans](https://github.com/52cik/github-hans)
- 原作者：楼教主（52cik）、沙漠之子（maboloshi）

本项目遵循 **GPL-3.0** 许可，保留上游 `LICENSE` 与署名。个人修订部分同样以 GPL-3.0 发布。

## 反馈

词条错误、漏译或扩展问题，请在本仓库 [Issues](../../issues) 反馈，并尽量附上页面链接与截图。与上游通用词库相关的问题，建议同时反馈给 [上游仓库](https://github.com/maboloshi/github-chinese/issues)。
