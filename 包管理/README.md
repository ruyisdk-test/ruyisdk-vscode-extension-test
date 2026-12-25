# 包管理

测试能否正确进行软件包安装、下载进度显示及软件源管理。

## 安装方法

插件预装。

## 测试结果

共 9 个测试用例，成功 5 个，失败 4 个。

| 测试用例 | 结果 | 备注 |
| :--- | :---: | :--- |
| [搜索并一键安装包](搜索并一键安装包.md) | 成功 |  |
| [查看安装进度与结果状态](查看安装进度与结果状态.md) | 失败 | [#304](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/304)，安装成功但 beta.1 无实时进度；修复提交已单独验证 |
| [安装失败的错误提示与重试](安装失败的错误提示与重试.md) | 成功 |  |
| [仓库管理](仓库管理.md) | 成功 | 仓库优先级修改与恢复 |
| [wlink不可见](wlink不可见.md) | 成功 | [#272](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/272) 已修复 |
| [英文包列表数量单复数显示](英文包列表数量单复数显示.md) | 成功 | [#297](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/297) 已修复 |
| [添加仅本地路径的软件包仓库](添加仅本地路径的软件包仓库.md) | 失败 | [#310](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/310) |
| [取消安装的提示信息](取消安装的提示信息.md) | 失败 | [#312](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/312) |
| [安装过程中包树状态显示](安装过程中包树状态显示.md) | 失败 | [#313](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/313) |
