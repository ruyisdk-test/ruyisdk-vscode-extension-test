# 切换镜像源后的软件包安装状态

## 操作步骤

1. 使用官方仓库安装 wlink。
2. 切换至同一索引版本的测试镜像仓库，更新索引并再次检查该软件包。

## 预期结果

同一版本在两个软件源下均可正常安装，软件包树状态与 CLI 一致。

## 测试结果

成功。官方源及测试镜像源均可安装 wlink 0.1.2-ruyi.20260501；两端均显示 wlink(1/2 installed)，无安装状态冲突。

[测试记录 SDK-05](https://github.com/qingwan12138/ruyisdk-vscode-tests/actions/runs/51733416994)
