# qq-float 下载

qq-float 是一款支持 QQ 和 Telegram 的桌面悬浮聊天工具。

[查看最新版本](https://github.com/bpking1/qq-float-releases/releases/latest) · [全部版本](https://github.com/bpking1/qq-float-releases/releases)

| 平台 | 下载文件 | 使用方法 |
| --- | --- | --- |
| Windows x64 | [qq-float-windows-x64.7z](https://github.com/bpking1/qq-float-releases/releases/latest/download/qq-float-windows-x64.7z) | 解压到可写目录，运行 `qq-float.exe`。需要 WebView2。 |
| Linux x64 | [qq-float-linux-x64.tar.xz](https://github.com/bpking1/qq-float-releases/releases/latest/download/qq-float-linux-x64.tar.xz) | 解压到独立可写目录，运行 `./qq-float`。需要 glibc 2.39+、WebKitGTK 4.1、tar 和 xz。 |

首次发布后上述下载链接生效。请下载对应平台的压缩包，GitHub 自动生成的 Source code 只包含本仓库的发布文件。

首次运行会生成配置文件。Windows 的 `config.json` 与程序在同一目录，Linux 默认使用 `~/.config/qq-float/config.json`。请妥善保管账号凭据，切勿将配置文件上传到此仓库。

### 更新

从旧版本迁移时，先退出应用，保留原配置，再解压新版。支持自动更新的版本会定期检查更新，也可以点击顶栏下载箭头手动检查。选择「更新并重启」前请先完成文件传输并保存草稿。客户端会验证签名清单和下载文件的 SHA-256。

本仓库只用于分发应用及更新信息。
