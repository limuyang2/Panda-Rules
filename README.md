# Panda-Rules

Panda 的独立签名规则源。当前 macOS 版本使用协议 v2、引擎级别 7、修订号 9。客户端首次升级到级别 7 后，支持通过签名快照添加同类应用、工具、项目类型和权限提示。生产发布须使用更高的修订号，内置版本相同的快照无需重复安装。

## 规则组成

- [策略](darwin/policy.yaml)包含智能清理分组、访问说明、工作区发现、16 条项目规则、17 条应用关联规则、34 个产品目录映射和空间分析保护。
- [共享基线](common/cache.yaml)只统计应用缓存。[通用规则](darwin/inventory.yaml)分别处理过期日志、诊断报告、缩略图、临时文件、旧版更新包、安装包和未完成下载。
- [应用规则](darwin/applications.yaml)共 49 条，覆盖 38 个应用标识。编辑器会话日志单独保留至少 30 天。Codex、T3 Code 只扫描可识别的浏览器缓存分区。
- [工具规则](darwin/tools.yaml)涵盖 27 个范围，新增 Dart 分析索引、NuGet HTTP 与 v3、Corepack 和 GitHub CLI。Maven 本地仓库只统计，保留本地发布的构件。
- 所有扫描条目必须声明内容类型 `category`、操作上限 `action`、影响 `effect` 和访问说明引用 `permission`。后者必须能在 `policy.permissions` 中找到。保护规则同时标明 `reason`。运行时的文件身份、归属、进程、锁、用户排除、系统权限和最终确认由客户端复查。

新工具复用 `tool.<短名>` 和平台授权的 `base`，用 `location` 指定相对路径，`children` 指定允许的一级子项。推荐先用 `action: inspect` 验收。应用缓存必须指定 `appCache`、`layout` 和 `under`。只允许已支持的布局，禁止绝对路径、脚本、命令和远程授权。字段说明和边界示例见相邻 Panda 工程的 `docs/rules/policy.md`。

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
