# Panda-Rules

Panda 的扫描与清理规则源。生产规则只在这里编写。每个平台清单显式引用共享片段和本系统的 YAML，编译后生成一份完整的 v2 快照。Panda 携带离线快照和可信公钥，通过 HTTPS 检查本仓库的签名包。

| 平台 | 最低引擎 | 发布文件 |
| --- | --- | --- |
| [macOS](darwin.yaml) | 11 | [darwin](releases/darwin/panda-rules.json) |
| [Windows](windows.yaml) | 8 | [windows](releases/windows/panda-rules.json) · 只读验证 |
| [Linux](linux.yaml) | 8 | [linux](releases/linux/panda-rules.json) · 只读验证 |

## 在哪里改

| 内容 | 规则文件 |
| --- | --- |
| SDK 组件、版本目录、展示名、是否允许逐项核对 | [darwin/sdks.yaml](darwin/sdks.yaml) |
| macOS 工作区、项目标记、Gradle 目录、权限提示、智能清理分组、应用关联和空间分析保护 | [darwin/policy.yaml](darwin/policy.yaml) |
| 通用项目模板和六类跨平台工具 | [common/projects.yaml](common/projects.yaml)、[common/tools.yaml](common/tools.yaml) |
| 工具缓存、版本化缓存、占用检查所用进程名 | [darwin/tools.yaml](darwin/tools.yaml) |
| 应用识别、缓存子目录、网络响应保留期 | [darwin/applications.yaml](darwin/applications.yaml)、[darwin/network-caches.yaml](darwin/network-caches.yaml) |
| 缓存统计、日志、安装包和排除项 | [common/cache.yaml](common/cache.yaml)、[darwin/inventory.yaml](darwin/inventory.yaml)、[darwin/protection.yaml](darwin/protection.yaml) |
| 客户端可解析的 v2 字段 | [schema/catalog.schema.json](schema/catalog.schema.json) |

每条规则声明 `category`、`action`、`effect` 和 `permission`。权限提示引用同一份包的 `policy.permissions`。保护规则声明 `reason`。共享片段不能覆盖同 ID 的其他规则。Windows 和 Linux 使用 `inspectionOnly: true`，不启用系统授权或自动清理。

## SDK 示例

在 [Android SDK](darwin/sdks.yaml) 的 `components` 下，每个键对应一个安装子目录。示例展示两种现有组件的声明。

```yaml
components:
  build-tools: {name: Build Tools, layout: version, action: review}
  platform-tools: {name: Platform Tools, layout: single, action: protect, reason: 多个开发工具共用 adb 和 fastboot。}
```

- 移除某一项就不再扫描该组件。新增同类组件直接声明名称、布局和动作。支持 `single`、`version`、`versionOrLatest`、`api`、`image`、`directory`、`pair` 和 Xcode 的 `applePlatform`。
- `review` 允许用户手动核对。根规则和组件都必须允许，仍需通过安装清单、身份、占用、排除项和整棵目录复核。系统安装及应用内置 SDK 始终只读。配置不能执行脚本、提权、自动选择 SDK 或永久删除。
- `javaPackages` 只豁免指定 Android 源码包的目录及直属 Java 源文件。数据库、密钥及其他子目录仍受保护。`internalLinks` 限定工具链别名所在的前缀，目标必须在同一安装包中，不能越界。
- Gradle 的 `children`、`outputs` 选择普通子目录，`versionedChildren`、`versionedOutputs` 选择版本目录下的子项。与受锁保护的共享构建缓存分开统计。

## 发布

将本仓库和客户端工程放在同一父目录中。维护者使用客户端提供的离线编译器，也可以使用预先构建的 pandarelease。每次改动为受影响的平台递增 `revision`，保留其他平台的修订号。仅修改已支持的布局、匹配条件、保护策略和提示时无需重发应用。

在本仓库根目录执行以下命令。签名私钥由维护者在仓库外保管，使用 `PANDA_SIGNING_KEY` 指定绝对路径，或使用发布工具默认路径。工具会核对私钥对应的公钥、[仓库公钥](publisher.pub)和客户端可信公钥，并在所有平台验证通过后才更新文件。

```sh
go -C ../Panda run ./cmd/pandarules -all -check ../Panda-Rules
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
