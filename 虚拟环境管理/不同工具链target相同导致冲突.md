# 不同工具链 target 相同导致冲突

## 操作步骤

1. 安装 `gnu-upstream` 和 `gnu-milkv-milkv-duo-bin` 两个工具链。
2. 执行 RuyiSDK: Create a New Venv，选择 generic profile。
3. 在工具链选择列表中同时勾选上述两个工具链。
4. 点击 OK，继续完成虚拟环境创建。

## 预期结果

两个工具链的 target 均为 `riscv64-unknown-linux-gnu`，应在选择时阻止同时勾选或提示目标元组冲突。

## 测试结果

失败。两个工具链仍可同时勾选，界面显示 2 Selected，继续创建虚拟环境时提示：

```text
致命错误：目标元组 riscv64-unknown-linux-gnu 已被请求的工具链之一涵盖
信息：目前，只有目标元组不同的工具链才能在一个虚拟环境中共存
```

相关 Issue：[#309](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/309)。
