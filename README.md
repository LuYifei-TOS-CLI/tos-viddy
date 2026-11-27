# viddy for TerraMaster TOS

使用 `viddy` 定时查看命令输出并回看历史。上游开发者为 Takumasa Sakao，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-viddy/releases)

每两秒刷新指定卷的容量信息。监视期间可以在界面中查看之前的结果。

```sh
viddy -n 2 'df -h /Volume1'
```

## 隐私与来源

运行你指定的命令并展示输出。命令的文件、网络及权限行为由所选命令决定。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/sachaos/viddy) · [二进制发行](https://github.com/sachaos/viddy/releases/tag/v1.3.1)
