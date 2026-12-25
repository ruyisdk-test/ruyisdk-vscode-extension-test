# 可视化 Build Project 编译

## 操作步骤

1. 打开包含 C 源文件的项目。
2. 激活 Ruyi 虚拟环境，点击 Build。
3. 使用 readelf 查看编译产物。

## 预期结果

调用虚拟环境交叉工具链，生成 RISC-V 产物。

## 测试结果

成功。编译成功，生成 ELF64 目标文件，Machine 为 RISC-V。

[测试记录 VENV-04](https://github.com/qingwan12138/ruyisdk-vscode-tests/actions/runs/51733416994)

![构建成功](img/0.1.9-beta.1-VENV-04.png)
