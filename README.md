# Panda-Rules

Panda 的扫描与清理规则源。生产规则只在这里编写。每个平台清单显式引用共享片段和本系统的 YAML，编译后生成一份完整的 v3 快照。Panda 携带离线快照和可信公钥，通过 HTTPS 检查本仓库的签名包。

| 平台 | 最低引擎 | 发布文件 |
| --- | --- | --- |
| [macOS](darwin.yaml) | 20 | [darwin](releases/darwin/panda-rules.json) |
| [Windows](windows.yaml) | 12 | [windows](releases/windows/panda-rules.json) · 只读验证 |
| [Linux](linux.yaml) | 12 | [linux](releases/linux/panda-rules.json) · 只读验证 |

## 在哪里改

| 内容 | 规则文件 |
| --- | --- |
| 发布回归样本 | [macOS](tests/darwin.yaml)、[Windows](tests/windows.yaml)、[Linux](tests/linux.yaml) |
| 分层类型、中英文标签、空间分析扩展名分组 | [common/types.yaml](common/types.yaml) |
| SDK 组件、版本目录、展示名、是否允许逐项核对 | [darwin/sdks.yaml](darwin/sdks.yaml) |
| macOS 工作区、项目标记、Gradle 目录、权限提示、智能清理分组、应用关联和空间分析保护 | [darwin/policy.yaml](darwin/policy.yaml) |
| 通用项目模板和五类跨平台工具 | [common/projects.yaml](common/projects.yaml)、[common/tools.yaml](common/tools.yaml) |
| 工具缓存、版本化缓存、占用检查所用进程名 | [darwin/tools.yaml](darwin/tools.yaml) |
| 浏览器分段响应、组件与扩展下载缓存、浏览器渲染缓存 | [darwin/browser-caches.yaml](darwin/browser-caches.yaml) |
| 应用识别、缓存子目录、网络响应保留期 | [darwin/applications.yaml](darwin/applications.yaml)、[darwin/network-caches.yaml](darwin/network-caches.yaml) |
| 缓存统计、日志、安装包和排除项 | [common/cache.yaml](common/cache.yaml)、[darwin/inventory.yaml](darwin/inventory.yaml)、[darwin/protection.yaml](darwin/protection.yaml) |
| 客户端可解析的 v3 字段 | [schema/catalog.schema.json](schema/catalog.schema.json) |

## 类型、操作和默认勾选

`type` 引用[类型字典](common/types.yaml)。用点号表示层级，每个节点都要声明中英文标签。可继续增加语言。标签用于列表与确认页，分类 ID 只表达内容含义。新增同一布局下的类型、调整文案或勾选策略时，只需修改并重新签发快照。

```yaml
types:
  configuration: {labels: {zh-Hans: 配置, en: Configuration}, tone: amber}
  configuration.loginState: {labels: {zh-Hans: 登录状态, en: Sign-in state}}
```

下面是 [macOS 应用关联规则](darwin/policy.yaml)中的一项。勾选本体时会保留登录状态。用户可在应用退出后手选它。

```yaml
- id: assoc.cookies
  root: http
  selector: bundle
  suffix: .binarycookies
  type: configuration.loginState
  action: review
  defaultSelected: false
  orphan: false
  permission: associated
  description: 移走 Cookie 可能导致退出登录，下次使用时需重新登录。
  translations:
    en: {description: "Removing cookies may sign you out. You may need to sign in again."}
```

| 字段 | 约定 |
| --- | --- |
| `type` | 最多 6 层，引用的每一级都要存在。标签含 `zh-Hans` 和 `en`，`tone` 向下继承 |
| `action` | `review` 可勾选，`inspect` 仅统计，`protect` 保留并说明原因 |
| `defaultSelected` | 扫描、项目、应用关联和 SDK 组件必须声明布尔值。只有 `review` 可以为真。不可越过会话权限、占用、归属、排除项和执行前检查 |
| `smart`、`section` | `smart: true` 参加智能清理。`section` 指向 `policy.sections`，分组提供标题、说明、图标和颜色 |
| `effect`、`description`、`reason` | 记录恢复代价、影响说明和受保护原因。组件可继承安装根的保护原因 |
| `permission` | 引用 `policy.permissions` 中的说明。其他语言放在 `policy.permissionTranslations.<语言>` 下 |
| `translations` | 按语言覆盖可展示字段，如 `translations.en.description`。依次回落到父语言和默认中文。操作、路径和授权不能通过翻译覆盖 |
| `orphan` | 仅精确标识可参与残留扫描。按同根最长后缀归属，先确定规则再检查此开关。未启用的后缀不会被宽泛规则重新收录 |

空间分析的 `fileGroups` 先按扩展名匹配，再检查 `inApp`，未命中时使用 `policy.analysis.type`。最多 7 个自定义分组和 1 个回落组。空间分析只接受用户主动选择。

含中文的规则、项目、分组、SDK 组件、关联项和保护说明应在对应对象的 `translations.en` 下填写 `name`、`description` 或 `reason`。产品名等通用文本可沿用原文。类型使用 `labels.zh-Hans` 和 `labels.en`，权限提示使用 `policy.permissionTranslations.en`。发布检查会报告缺少英文或英文仍含汉字的字段。翻译仅用于展示，扫描条件、授权和勾选策略由独立字段决定。

Windows 和 Linux 的清单使用 `inspectionOnly: true`，将共享规则的 `review` 收窄到 `inspect` 并取消默认勾选。只读目标不启用应用管理和文件回收。共享片段改动后，核对并递增所有受影响平台的修订号。

## 智能清理的应用缓存与应用关联

macOS 修订 23 使用引擎 20。每条应用规则用 `appCache` 指定 Bundle ID，`under` 给出相对逻辑根的应用目录，`layout` 选择文件格式。应用须唯一安装并已退出，文件还要通过本机占用、身份和排除项检查。

- 引擎 20 新增 `xcodeDeviceSupport`（`~/Library/Developer/Xcode` 下各平台 `* DeviceSupport` 真机调试符号，按版本分组、`activity: files`）与 `konanCache`（`~/.konan` 下预编译 Kotlin/Native 工具链与依赖缓存，客户端仅在组内完全自包含时放行内部硬链接与相对符号链接），支持 `homebrewCache` 配置 `children: ["downloads", "api", "bootsnap"]`（`downloads` 保持逐文件核对、跳过 `.incomplete`），补齐 `GraphiteDawnCache` 渲染缓存布局与 `Codex` / `T3 Code` / `ZCode` 规则及应用目录映射。

- 引擎 18 在 `darwin/policy.yaml` 的 `policy.electronUpdater` 中声明 `dirSuffixes`、`pendingDir`、`manifestFile`、`rootArchives`、`archTokens` 和 `prereleaseTags`，配合 `darwin/inventory.yaml` 的 `cache.electron-updater`（`layout: electronUpdater`，默认不勾选）完全由规则仓库驱动；引擎 19 新增 `cleanManifest: true` 允许在同批次归档移走后再延后清理已核验旧版本的 `manifestFile`，并将所有可核对工具、项目和 SDK 的占用策略（`processes` 精确名 / 尾缀 `*` 前缀或 `activity: files`）统一收口到规则仓库，移除客户端硬编码进程表及冗余的 `source` / 无效 `exclude` / `review` 死 `reason` 字段（Windows/Linux 同步升至修订 4，剔除降级后残留的 `processes`）。客户端负责读取已安装应用的 `app-update.yml` 核对归属、比对语义化版本（仅放行不高于当前已安装版本）及校验 SHA-512，自动保留待安装的新版本及未识别文件。
- 引擎 17 在 `policy.associations` 下新增 `byHost`、`cookies`、`groupContainers`、`scripts` 和 `launchAgents` 五个 macOS 关联根，并开放 `assoc.support`、`assoc.containers`、`assoc.shipit`、`assoc.byhost` 与 `assoc.launch-agents` 的残留扫描（高风险项默认不勾选，客户端强制禁止 `scripts` 与 `groupContainers` 启用 `orphan: true`，`launchAgents` 残留仅在目标可执行文件确认缺失时出现）。

- `chromiumSparse` 在 `caches` 下识别浏览器配置中的 `Cache/Cache_Data/<16 位小写十六进制键>_s`。与原有网页缓存分开勾选。
- `chromiumPackages` 在 `appSupport` 下只匹配 `component_crx_cache` 和 `extensions_crx_cache` 的直属文件，文件名为 64 位小写十六进制键。当前保留最近 30 天的数据。可配置 `exclude: [[extensions_crx_cache]]` 只统计组件下载包。
- 两个新布局均声明 `recursive: true`，默认不勾选。应用主目录、已安装扩展、登录状态、离线站点和更新中的临时文件均不参与。已安装应用的标识、可选范围和默认值在规则内配置。
- `url` 限制为 `fsCachedData` 下的 UUID 或 32、40、64 位十六进制键。保留 WebKit 目录和数据库。新增的三个网络缓存规则均保留最近 30 天并默认不选。

## SDK 示例

在 [Android SDK](darwin/sdks.yaml) 的 `components` 下，每个键对应一个安装子目录。示例展示两种现有组件的声明。

```yaml
components:
  build-tools: {name: Build Tools, layout: version, type: sdk.android.buildTools, action: review, defaultSelected: false}
  platform-tools: {name: Platform Tools, layout: single, type: sdk.android.tools, defaultSelected: false, action: protect, reason: 多个开发工具共用 adb 和 fastboot。}
```

- 移除某一项就不再扫描该组件。新增同类组件直接声明名称、布局和动作。支持 `single`、`version`、`versionOrLatest`、`api`、`image`、`directory`、`pair` 和 Xcode 的 `applePlatform`。
- `review` 允许用户手动核对。根规则和组件都必须允许，仍需通过安装清单、身份、占用、排除项和整棵目录复核。系统安装及应用内置 SDK 始终只读。配置不能执行脚本、提权、绕过确认或永久删除。当前 SDK 组件均默认不勾选。`protectedVersions: [latest]` 允许保留命令行工具的共享版本。
- `javaPackages` 只豁免指定 Android 源码包的目录及直属 Java 源文件。数据库、密钥及其他子目录仍受保护。`internalLinks` 限定工具链别名所在的前缀，目标必须在同一安装包中，不能越界。
- Gradle 的 `children`、`outputs` 选择普通子目录，`versionedChildren`、`versionedOutputs` 选择版本目录下的子项。与受锁保护的共享构建缓存分开统计。

## 目录核对与占用

macOS 引擎 15 支持 `activity: files`，根据目标目录中的实际文件判断占用，不与 `processes` 同时使用。Gradle、Maven、pnpm、node_modules、Pods 和用户级 SDK 的清理项默认不勾选。Windows 和 Linux 使用 [Maven 只读声明](common/maven-readonly.yaml)。

- `policy.gradle.wholeBuild` 控制已验证 Gradle 模块的整目录入口。通过 `preserveNames`、`preserveExtensions`、`sourceExtensions` 和 `generatedSources` 声明需要保留的内容与生成源码范围。关闭整目录时使用 `gradleOutputs.outputs`。含 APK、AAB、AAR 等发布文件时展示 `gradleRelease` 的备份提示。
- `gradleLocal` 仅选择项目中指定的缓存子目录，保留项目配置、锁和密钥。共享依赖和 Maven 本地构件可能无法重新下载。只对匹配 Gradle 转换布局和 `javaSourcePaths` 的 Java 包源码放宽名称判断。
- `packageLinks` 限制用户 JDK 的内部工具链别名。越界链接、身份异常和占用冲突仍由客户端拒绝。
- `scope: gradle` 使用 `build/` 或 `.gradle/` 下的合成路径，验证编译输出、发布物、状态缓存和敏感项。

## 版本化缓存与符号链接

macOS 引擎 14 起，`pnpm.store` 在每个 `v<数字>` 下使用 `versionedChildren: [files, index, dir-clone-cache]`。每个子目录单独核对，保留版本根、`projects` 和版本顶层文件。子目录清单决定扫描范围，`defaultSelected: false` 保持默认未选。

`linkReview: files` 只对允许核对且声明占用检查策略的递归工具规则生效。遇到符号链接时，仅将核实过的普通文件加入确认清单，保留目录和链接，不进入链接目标。每组超过 50,000 个普通文件时只显示占用。硬链接、排除项、敏感内容和读取错误仍会阻止操作。未启用的工具继续保留含链接的分组。使用 `linked: true` 的工具样本验证组内含链接时普通文件的策略。

## Go 混合缓存

`go.build` 使用 `mixedShardReview: files`。它要求 macOS 引擎 13 和 `action: review`，只在核对时展开分片内的普通对象。目录式可执行缓存由 `go.executables` 单独统计。移除该字段可恢复混合分片只读。Windows、Linux 的只读编译结果不含此字段。

## 回归与差异检查

每个平台在 `tests/<platform>.yaml` 中维护 `cases`。使用合成路径、稳定的规则和类型 ID，不包含个人文件名或本机数据。样本文件不参与生产清单。命中样本核对 `rule`、`type`、`action` 和 `defaultSelected`，未命中写 `expect: miss`。文件分类样本直接断言类型 ID。

```yaml
cases:
  log-expired:
    scope: smart
    root: logs
    path: Sample/app.log
    ageDays: 31
    expect: {rule: logs.old, type: log.application, action: review, defaultSelected: true}
  log-cutoff:
    scope: smart
    root: logs
    path: Sample/app.log
    ageDays: 30
    expect: miss
```

`pandarelease -check` 无需私钥，验证三平台样本并与仓库中已签名的发布包比较。可加 `-json` 输出机器可读报告，加 `-fail-on-risk` 在发现新增可选范围、默认勾选、保护或路径变化等风险时返回非零状态。已重新签名时，用 `-baseline` 提供上一版完整的 releases 目录。发布前应核对所有风险项。规则测试、修订号或签名校验失败时不写入任何平台的签名包。

## 发布

将本仓库和客户端工程放在同一父目录中。维护者使用客户端提供的离线编译器，也可以使用预先构建的 pandarelease。每次改动为受影响的平台递增 `revision`，保留其他平台的修订号。仅修改已支持的布局、匹配条件、保护策略和提示时无需重发应用。

在本仓库根目录执行以下命令。签名私钥由维护者在仓库外保管，使用 `PANDA_SIGNING_KEY` 指定绝对路径，或使用发布工具默认路径。工具会核对私钥对应的公钥、[仓库公钥](publisher.pub)和客户端可信公钥，并在所有平台验证通过后才更新文件。

```sh
go -C ../Panda run ./cmd/pandarules -all -check ../Panda-Rules
go -C ../Panda run ./cmd/pandarelease -check ../Panda-Rules
go -C ../Panda run ./cmd/pandarelease -publish ../Panda-Rules
git status --short
```

审查并一同提交 YAML 与对应的 `releases/<platform>/panda-rules.json`，推送到 main 后生效。只提交 YAML 不会改变已发布的快照。版本回退应以更高修订号重新签发所需内容。签名覆盖平台、引擎要求、修订号和规则原文。发布包可读，禁止包含私人路径、凭据或扫描结果。

## 客户端更新

官方源通过 [GitHub Contents 接口](https://docs.github.com/en/rest/repos/contents#get-repository-content) 读取 main，使用 `Accept: application/vnd.github.raw+json`。macOS 下载地址如下。

```text
https://api.github.com/repos/limuyang2/Panda-Rules/contents/releases/darwin/panda-rules.json
```

首次启动后台检查，成功后六小时内不重复自动检查。设置中可手动检查、关闭自动检查、导入本地签名包或回退。网络失败、签名错误、平台不匹配或引擎过旧时继续使用本地可用版本。客户端不会从远端自动信任新公钥。
