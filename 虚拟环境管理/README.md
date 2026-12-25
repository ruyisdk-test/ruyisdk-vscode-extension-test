# 虚拟环境管理

测试能否正常进行虚拟环境管理。

## 安装方法

插件预装。

## 测试结果

共 10 个测试用例，成功 9 个，失败 1 个。

| 测试用例 | 结果 | 备注 |
| :--- | :---: | :--- |
| [自动检测并列出现有虚拟环境](<自动检测并列出现有虚拟环境.md>) | 成功 |  |
| [创建虚拟环境](<创建虚拟环境.md>) | 成功 |  |
| [管理和激活虚拟环境](<管理和激活虚拟环境.md>) | 成功 |  |
| [配置 sysroot](<配置sysroot.md>) | 成功 |  |
| [可视化 Build Project 编译](<可视化build project编译.md>) | 成功 |  |
| [sysroot 配置输入非法字符](<sysroot配置输入非法字符.md>) | 成功 |  |
| [Emulator 版本排序](<emulator排序意义不明.md>) | 成功 |  |
| [最新版工具链排序问题](<最新版工具链排序问题.md>) | 成功 |  |
| [同一工具链选择多个版本](<同一工具链选择多个版本.md>) | 成功 | [#295](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/295) 已修复 |
| [不同工具链 target 相同导致冲突](<不同工具链target相同导致冲突.md>) | 失败 | [#309](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/309) |
