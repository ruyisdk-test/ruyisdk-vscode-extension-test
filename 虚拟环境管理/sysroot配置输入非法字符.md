# sysroot 配置输入非法字符

## 操作步骤

1. 打开创建虚拟环境向导。
2. 在 sysroot 路径输入不存在的非法路径。

## 预期结果

拒绝无效路径，不允许继续创建虚拟环境。

## 测试结果

成功。输入无效路径后提示 Please enter a path that exists，不能继续。

[测试记录 VENV-02](https://github.com/qingwan12138/ruyisdk-vscode-tests/actions/runs/51733416994)

![无效路径提示](img/invalid.png)
