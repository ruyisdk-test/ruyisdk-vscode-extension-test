# RuyiSDK管理

测试 Ruyi 包管理器版本管理、引导及插件基础功能。

## 测试结果

共 18 个测试用例，成功 16 个，失败 2 个。

| 测试用例 | 结果 | 备注 |
| :--- | :---: | :--- |
| [自动检测与安装](<自动检测与安装.md>) | 成功 |  |
| [多版本管理](<多版本管理.md>) | 成功 |  |
| [Ruyi 版本更新提示](<ruyi版本更新提示.md>) | 成功 |  |
| [主页插件引导](<主页插件引导.md>) | 成功 |  |
| [Marketplace 搜索 Keywords](<Marketplace搜索KeyWords.md>) | 成功 |  |
| [RuyiSDK Home 界面](<ruyisdk home界面.md>) | 成功 |  |
| [路径弹窗](<路径弹窗.md>) | 成功 |  |
| [i18n](<i18n.md>) | 成功 |  |
| [切换软件源时刷新软件包状态](<ruyi package 切换镜像源时，需手动刷新当前的软件包状态.md>) | 成功 |  |
| [切换镜像源后的软件包安装状态](<ruyi存在多个镜像源时，存在软件包安装冲突（状态异常）.md>) | 成功 |  |
| [版本切换过程中中英文切换](<版本切换过程中中英文切换不灵活.md>) | 成功 | 0.1.5 → 0.1.6-beta.1 版本对照 |
| [包树搜索保留输入大小写](<包树搜索会将输入强制转为小写.md>) | 成功 |  |
| [下载进度与软件包大小一致性](<下载进度显示的软件包大小不一致.md>) | 成功 | [#270](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/270) 进度格式测试 |
| [包更新失败提示改版](<包更新失败提示改版.md>) | 成功 |  |
| [过低的 Ruyi 版本时显示提示](<过低的如意版本时显示提示.md>) | 成功 |  |
| [搜索有结果时仍提示未找到结果](<搜索有结果时仍提示未找到结果.md>) | 成功 | [#271](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/271) 已修复 |
| [侧栏专用命令隐藏](<侧栏专用命令隐藏.md>) | 失败 | [#308](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/308) 修复不完整 |
| [开发板文档右键复制](<开发板文档右键复制.md>) | 失败 | [#311](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/311) |
