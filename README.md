# Panda-Rules

Panda 的独立规则源。当前 macOS 清单使用协议 v2、引擎能力 6，修订号为 8，与 Panda 内置规则包保持一致。本仓库只维护规则与随附 Schema，编译器、客户端能力与签名工具由相邻的 Panda 工程提供。

## 规则组成

- [共享缓存统计](common/cache.yaml)：应用管理中的 `caches` 通用只读统计（自动排除工具缓存子树）。
- [macOS 通用规则](darwin/inventory.yaml)：智能清理的 30 天前旧日志与诊断报告（`.log`、`.ips`、`.crash`、`.diag`、`.spin`、`.hang`）、通用缩略图与临时缓存、Sparkle 旧版更新包，以及下载目录顶层安装包与未完成浏览器下载（`.dmg`、`.pkg`、`.download`、`.crdownload`、`.part`）。
- [应用专属缓存规则](darwin/applications.yaml)：覆盖主流浏览器（Chrome、Chromium、Edge、Brave、Arc、Dia、Vivaldi、Opera、Firefox、Zen）、编辑器与 AI 应用（VS Code、Cursor、Windsurf、Zed、Sublime Text、ChatGPT、Claude、LM Studio）及媒体/设计/协作应用（IINA、Figma、Notion、Obsidian、Discord、Slack、Postman、飞书、Spotify、网易云音乐、QQ 音乐、Telegram、Zoom、腾讯会议、QQ、Sketch、Blender、DaVinci Resolve），共 43 条规则。引擎能力 6 起无需等待过期天数，但客户端始终核实唯一安装归属、退出状态和纯缓存子目录布局，保护 Cookies、登录态、配置与聊天记录。
- [工具缓存规则](darwin/tools.yaml)：覆盖 Homebrew、npm、CocoaPods、Android Studio、JetBrains IDE、Go、pip、uv、pnpm、Yarn、Bun、Cargo、Maven、SwiftPM、Dart/Flutter Pub、Xcode、iOS 模拟器、Android SDK、Docker Buildx、Playwright、TypeScript 与 Electron 共 22 类开发工具缓存。首批 5 类需引擎能力 2，`goBuildCache` 需 3，其余 16 类及 `appSupport` 逻辑根需 6。

## 验证与构建

将两个仓库分别放在同一父目录下的 `Panda` 和 `Panda-Rules`。使用 Panda 的 Go 模块，在本仓库根目录执行以下命令：

```sh
go -C ../Panda run ./cmd/pandarules -for-app darwin -check ../Panda-Rules/darwin.yaml
go -C ../Panda run ./cmd/pandarules -for-app darwin -out ../Panda-Rules/build ../Panda-Rules/darwin.yaml
```

[清单](darwin.yaml)显式列出参与编译的 YAML 来源。更改内容时递增 `revision`，保持已有规则 ID 稳定。随附的 [Schema](schema/catalog.schema.json) 用于编辑器提示，最终校验以兼容版本 Panda 的编译器为准。

## 签名发布

私钥由发布者在仓库外保管。将 `PANDA_SIGNING_KEY` 设为外部私钥文件的绝对路径，在编译通过后执行以下命令。只有生成的 `build/release/panda-rules.json` 需要分发；可信公钥通过独立渠道交付，禁止从更新包中自动信任新公钥。

```sh
go -C ../Panda run ./cmd/pandarelease -key "$PANDA_SIGNING_KEY" -out ../Panda-Rules/build/release ../Panda-Rules/build/catalog.darwin.json
```

客户端手动导入时选择 `build/release` 目录；网络分发时使用直接返回签名包的 HTTPS 文件地址。远程回退需将上一份内容以更高修订号重新发布。
