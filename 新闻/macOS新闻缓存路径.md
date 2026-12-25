# macOS 新闻缓存路径

## 操作步骤

1. 检查插件在 macOS 下的缓存目录解析。
2. 在 macOS 中打开新闻卡片，并切换中文和英文。

## 预期结果

缓存读取路径使用 macOS 的 Ruyi 缓存目录，新闻卡片可正常显示双语正文。

## 测试结果

成功。缓存目录解析已调整为 ~/Library/Caches/ruyi；配置绝对路径 XDG_CACHE_HOME 时优先使用该路径。macOS 下新闻卡片正常打开并切换中英文。

相关 Issue：[#294](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/294)；[缓存目录实现](https://github.com/ruyisdk/ruyisdk-vscode-extension/blob/0.1.9-beta.1/src/news/news.helper.ts)。

[测试记录 NEWS-02（macOS）](https://github.com/qingwan12138/ruyisdk-vscode-tests/actions/runs/51733416994)
