# 配置 sysroot

## 操作步骤

1. 进入创建虚拟环境向导，配置 sysroot 来源。
2. 分别选择 Copy 和 Symlink，使用同一个 headers 目录。
3. 创建环境后修改原目录文件，检查 sysroot 文件内容。

## 预期结果

Copy 保留原始副本，Symlink 跟随源文件变化，两个环境均创建成功。

## 测试结果

成功。Copy 和 Symlink 两种方式均返回创建成功；修改源文件后 Copy 内容仍为 original，Symlink 内容为 changed。

[测试记录 VENV-SYSROOT](https://github.com/qingwan12138/ruyisdk-vscode-tests/actions/runs/51733416994)

![sysroot 环境创建完成](img/0.1.9-beta.1-VENV-SYSROOT.png)
