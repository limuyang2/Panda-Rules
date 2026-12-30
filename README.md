# Panda-Rules

Panda 的独立规则源。当前提供 macOS 只读统计清单，版本 2 在内置修订 1 上明确了安装包类型，匹配范围保持一致。本仓库只维护规则，编译器、客户端能力和签名工具由相邻的 Panda 工程提供。

## 验证与构建

将两个仓库分别放在同一父目录下的 Panda 和 Panda-Rules。使用 Panda 的 Go 模块，在本仓库根目录执行以下命令。

```sh
go -C ../Panda run ./cmd/pandarules -for-app darwin -check ../Panda-Rules/darwin.yaml
go -C ../Panda run ./cmd/pandarules -for-app darwin -out ../Panda-Rules/build ../Panda-Rules/darwin.yaml
```

[清单](darwin.yaml) 显式列出 [共享规则](common/cache.yaml) 和 [macOS 规则](darwin/inventory.yaml)。更改内容时递增 revision，保持已有规则 ID 稳定。随附的 [Schema](schema/catalog.schema.json) 用于编辑器提示，校验以兼容版本 Panda 的编译器为准。

## 签名

私钥由发布者在仓库外保管。将 PANDA_SIGNING_KEY 设为外部私钥文件的绝对路径，在编译通过后执行以下命令。只有生成的 build/release/panda-rules.json 需要分发。可信公钥通过独立渠道交付，禁止从更新包中自动信任新公钥。

```sh
go -C ../Panda run ./cmd/pandarelease -key "$PANDA_SIGNING_KEY" -out ../Panda-Rules/build/release ../Panda-Rules/build/catalog.darwin.json
```

客户端手动导入时选择 build/release 目录。网络分发时使用直接返回签名包的 HTTPS 文件地址。远程回退需将上一份内容以更高修订号重新发布。本仓库未配置远程发布或托管。
