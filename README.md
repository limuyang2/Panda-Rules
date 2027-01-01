# Panda-Rules

Panda 的独立签名规则源。三个平台共用 v2 协议和一份 [Schema](schema/catalog.schema.json)。在清单中声明一次平台，编译成独立的完整快照。修订号按平台递增。

| 清单 | 最低引擎 / 修订 | 规则范围 |
| --- | --- | --- |
| [macOS](darwin.yaml) | 10 / 12 | 170 条扫描、18 条项目、17 条应用关联和 34 个产品目录映射。需要引擎 10 |
| [Windows](windows.yaml) | 8 / 1 | 8 条扫描、14 条项目，含 Chrome 和 DirectX 着色器缓存，只读验证 |
| [Linux](linux.yaml) | 8 / 1 | 8 条扫描、14 条项目，含 Chrome 和 Mesa 着色器缓存，只读验证 |

Windows 与 Linux 可编译、签名和测试规则，目前桌面端仍只支持主动选择目录分析。发布规则不会启用这两个平台的自动扫描、系统权限或回收。

## 维护规则

- [共享工具](common/tools.yaml)涵盖 npm、Go、pip、Cargo、Maven 和 Android SDK。Maven 本地仓库保留 `protect`，避免影响未发布的构件。各系统在本地绑定逻辑根。
- [共享项目](common/projects.yaml)使用 `projectTemplates` 保存 14 个定义。在各平台的 `policy.projects` 列表中按 ID 引用，也可以穿插平台专属的完整对象。可参考 [macOS 策略](darwin/policy.yaml)、[Windows 策略](windows/policy.yaml)和 [Linux 策略](linux/policy.yaml)。
- 平台目录保存应用标识、具体缓存子目录、访问说明与工作区。macOS 的[应用规则](darwin/applications.yaml)使用 `appCache` 指定 Bundle ID。Windows 与 Linux 使用 `appId` 标记 `.exe` 或 `.desktop` 名。应用缓存只匹配已支持的 `layout` 与对应的 `under`。
- 新工具可用 `tool.<短名>`、`base: caches` 和 `location` 路径段指定原生缓存位置下的子树。Windows 的 LocalAppData 不能整体统计，动态工具位置必须以 `cache` 结尾。macOS 的 [52 个工具范围](darwin/tools.yaml)包含上述六个共享定义和本平台的 46 条规则。
- macOS 的 [54 条应用布局规则](darwin/applications.yaml)与 [50 条旧网络缓存规则](darwin/network-caches.yaml)覆盖 85 个应用标识。后者只匹配精确应用目录下超过 30 天的 `fsCachedData` 文件，保留账户、聊天数据、附件、数据库和沙盒。
- [路径保护](darwin/protection.yaml)避开 Poetry 虚拟环境、PDM 安装包与插件、pnpm dlx、R 依赖、模型和同步数据。Deno、Bazel 和 Terraform 通过工具规则本身声明保护原因。修订 10 新增规则逐条记录 [Mole 1.78.0](https://github.com/tw93/Mole/tree/4dd5c5a7cd04e9e3d9f1d7a4c912fc546a0b938b) 的来源位置。只复用经核对的目录和保留条件，客户端不会执行上游脚本。
- 修订 11 新增 Gradle 依赖与转换缓存、Go 可执行缓存、Android Studio 工作缓存、Kimi Code 和 Bun 转译缓存，均为只读。项目的 `gradleLocal` 与 `gradleOutputs` 按允许的 `outputs` 汇总。绿联云使用已核对的 Electron 包名，T3 Code 待安装更新受保护。
- [SDK 规则](darwin/sdks.yaml)单独维护 Android、Xcode、JDK 和 .NET 安装范围。Android 的 `children` 指定展示目录，`reviewChildren` 指定允许逐组件确认的子集。SDK 根目录、系统共享安装和核心工具禁止清理。用户级组件仍需客户端独立核对安装标识、文件身份、占用和排除项。
- 每条扫描规则声明内容类型 `category`、操作上限 `action`、影响 `effect` 和访问说明引用 `permission`。保护项必须提供 `reason`。权限文案由 `policy.permissions` 提供，系统授权和文件操作由客户端复核。
- Windows、Linux 清单的 `inspectionOnly: true` 会将共享的 `review` 降为 `inspect`，保留原有保护。运行时独立拒绝可操作规则。禁止脚本、命令、任意绝对路径或远程授权。

每份清单只允许引用 `common/` 和本系统目录里的显式文件。重复 ID、缺失引用和重复保护都将报错。更改共享内容后，逐个平台比较产物，只递增内容发生变化的修订号。生产发布须高于该平台的内置和已发布版本。

## 验证与编译

将 Panda 与 Panda-Rules 放在同一父目录下。使用支持引擎级别 10 的 Panda 编译器，在本仓库根目录执行。

```sh
go -C ../Panda run ./cmd/pandarules -all -check ../Panda-Rules
go -C ../Panda run ./cmd/pandarules -all -out ../Panda-Rules/build/catalogs ../Panda-Rules
```

只验证一个平台时，使用 `-for-app` 指定目标系统。

```sh
go -C ../Panda run ./cmd/pandarules -for-app darwin -check ../Panda-Rules/darwin.yaml
```

## 签名与发布

私钥由发布者在仓库外保管。`PANDA_SIGNING_KEY` 需指向私钥文件的绝对路径。可信公钥通过独立渠道交付。

```sh
go -C ../Panda run ./cmd/pandarelease -all -key "$PANDA_SIGNING_KEY" -out ../Panda-Rules/build/release ../Panda-Rules/build/catalogs
```

工具只写本地文件。只分发 `build/release/<platform>/panda-rules.json`。本地导入时选择对应平台的子目录，网络更新使用直接返回该平台签名包的 HTTPS 地址。发布端如需回退，以更高的修订号重新发布历史内容。
