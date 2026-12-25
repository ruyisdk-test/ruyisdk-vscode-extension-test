# 没有 bash 时带 venv 构建

## 操作步骤

1. 在没有 bash 的 Linux 环境中打开 C 项目。
2. 创建虚拟环境，激活后点击 Build。

## 预期结果

通过 sh 正常构建；如虚拟环境依赖 bash，应明确提示。

## 测试结果

失败。激活终端仍依赖 /bin/bash；Build 回退到 sh 后加载 ruyi-activate 失败，提示 ruyi-deactivate: not a valid identifier，构建失败。

相关 Issue：[#307](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/307)。
