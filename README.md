# broot for TerraMaster TOS

使用 `broot` 在终端交互搜索和浏览目录树。上游开发者为 Denys Séguret，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-broot/releases)

将路径替换为要浏览的目录。打开界面后，可以输入名称筛选条目。

```sh
BR_INSTALL=no broot /Volume1/资料
```

## 隐私与来源

程序按当前用户权限读取文件名和目录结构。示例跳过 Shell 集成安装。界面中的打开和自定义动作可调用用户配置的外部程序。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://dystroy.org/broot) · [二进制发行](https://github.com/Canop/broot/releases/tag/v1.62.0)
