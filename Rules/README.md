# Emby 直连规则

本目录中的 Emby 直连规则分为两种格式，请按客户端使用：

| 文件 | 适用内核/客户端 | 格式 |
|---|---|---|
| `EmbyDirect.yaml` | MyClash（Mihomo / Clash.Meta） | Mihomo YAML 规则集 |
| `EmbyDirect.srs` | OwnBox、v2rayN（sing-box 核心） | sing-box 二进制规则集 |

**注意：** `.srs` 是 sing-box 编译后的二进制规则集，不是文本文件，不能像 YAML 一样在文件内部添加注释。因此，`.srs` 的用途说明统一写在本 README 中。

两个文件对应同一份 Emby 直连域名规则，更新域名时请保持两种格式同步。