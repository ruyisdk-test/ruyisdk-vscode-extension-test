# wlink不可见

## 操作步骤

1. 终端执行 `ruyi list --name-contains wlink`。
2. 打开插件侧边栏，搜索 wlink。
3. 展开 board-util/wlink，检查软件包及版本是否与 CLI 一致。

## 预期结果

能看到 board-util/wlink 及其两个版本。

## 测试结果

成功。插件侧边栏正常显示 board-util 分类，搜索 wlink 后可展开两个版本：

- `0.1.2-ruyi.20260501`
- `0.1.1-ruyi.20250524+git.217f0e51`

版本集合与 CLI 一致。

相关 Issue：[#272](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/272)；[回归记录 PKG-272](https://github.com/qingwan12138/ruyisdk-vscode-tests/actions/runs/51733416994)。

![0.1.9-beta.1 搜索 wlink](img/0.1.9-beta.1-PKG-272.png)

## 历史失败记录

此前插件中没有 board-util 分类，搜索 wlink 也搜不到。

![历史 CLI 列表](img/wlink1.png)

![历史插件侧边栏](img/wlink2.png)
