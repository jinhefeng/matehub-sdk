# MateHub SDK

[中文开发指南与下载](https://matehub.dev/sdk/) · [Developer guide and downloads](https://matehub.dev/sdk/) · [Releases](https://github.com/jinhefeng/matehub-sdk/releases)

## 中文

使用 MateHub SDK 开发工作区插件、群工具和群应用。请在 Releases 中下载所需版本的 `matehub-sdk-版本号.zip` 和同名的 `.sha256` 文件，核对摘要后解压。GitHub 自动生成的源码归档仅包含本仓库的说明。

在解压目录阅读 `DEVELOPMENT.zh-CN.md`，用 `COMPATIBILITY.md` 核对所需的客户端构建号。使用 Python 3.11 或更高版本运行本机自检。

```sh
python3 -BS -m plugin_sdk.lab selftest
```

## English

Use MateHub SDK to build workspace plugins, group tools and group apps. Download the versioned SDK ZIP and its matching `.sha256` file from Releases. Verify the checksum before extracting the archive. GitHub’s automatic source archives contain only this repository’s documentation.

Read `DEVELOPMENT.zh-CN.md` and check the required Desktop build in `COMPATIBILITY.md`. Run the command above from the extracted directory with Python 3.11 or later.
