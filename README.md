# 针对 RuyiSDK VSCode 插件的测试

## 测试说明

验证 VSCode 插件的核心功能及关键路径，包括 RuyiSDK 管理、包管理、提取源码包与编译、新闻和虚拟环境管理。

## 安装方法

- 从仓库发行页面下载插件的 VSIX 文件，在 VSCode 中执行 Install from VSIX... 安装。
- 从 VSCode Marketplace 搜索 RuyiSDK 并安装插件。

## 环境配置

- 插件版本：[0.1.9-beta.1](https://github.com/ruyisdk/ruyisdk-vscode-extension/releases/tag/0.1.9-beta.1)
- OS：Ubuntu 24.04 x86_64
- VS Code 版本：1.134.0、1.149.0
- Ruyi 版本：[0.56.0-beta.20261217](https://github.com/ruyisdk/ruyi/releases/tag/0.56.0-beta.20261217)、[0.55.0](https://github.com/ruyisdk/ruyi/releases/tag/0.55.0)（兼容性回归）
- 兼容性测试：Ubuntu 22.04、Ubuntu 24.04（x86_64 / ARM64）、Debian 12、Debian 13、Fedora 44、openEuler 24.03、Arch Linux、macOS 15 ARM64

## 测试结果

共 52 个测试用例，成功 44 个，失败 8 个。

| 测试模块 | 用例数 | 成功 | 失败 |
| :--- | :---: | :---: | :---: |
| [RuyiSDK管理](<RuyiSDK管理/README.md>) | 18 | 16 | 2 |
| [包管理](<包管理/README.md>) | 9 | 5 | 4 |
| [提取源码包与编译](<提取源码包与编译/README.md>) | 6 | 5 | 1 |
| [新闻](<新闻/README.md>) | 9 | 9 | 0 |
| [虚拟环境管理](<虚拟环境管理/README.md>) | 10 | 9 | 1 |
| 合计 | 52 | 44 | 8 |

### 失败用例

| 测试用例 | 结果 | 备注 |
| :--- | :---: | :--- |
| [侧栏专用命令隐藏](<RuyiSDK管理/侧栏专用命令隐藏.md>) | 失败 | [#308](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/308) 修复不完整 |
| [开发板文档右键复制](<RuyiSDK管理/开发板文档右键复制.md>) | 失败 | [#311](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/311) |
| [查看安装进度与结果状态](<包管理/查看安装进度与结果状态.md>) | 失败 | [#304](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/304)，安装成功但 beta.1 无实时进度；修复提交已单独验证 |
| [添加仅本地路径的软件包仓库](<包管理/添加仅本地路径的软件包仓库.md>) | 失败 | [#310](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/310) |
| [取消安装的提示信息](<包管理/取消安装的提示信息.md>) | 失败 | [#312](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/312) |
| [安装过程中包树状态显示](<包管理/安装过程中包树状态显示.md>) | 失败 | [#313](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/313) |
| [没有 bash 时带 venv 构建](<提取源码包与编译/没有bash时带venv构建失败.md>) | 失败 | [#307](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/307) |
| [不同工具链 target 相同导致冲突](<虚拟环境管理/不同工具链target相同导致冲突.md>) | 失败 | [#309](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/309) |
