# Link-Yu08 DSH Plugins

Link-Yu08 的 DSH（DeepSeek Harness）插件索引。当前为初始化状态，尚未列出插件。

## 在 DSH 中使用

打开「插件 → 发现」，添加索引源：

- Git 仓库：`git+https://github.com/Link-Yu08/dsh-plugin-index.git`
- 直接 JSON：`https://raw.githubusercontent.com/Link-Yu08/dsh-plugin-index/main/index.json`

## 往索引里添加插件

`index.json` 使用 DSH 插件索引格式 1。每个插件条目需要提供 `name` 和至少一个版本的 `versions`；每个版本需要 `version`、`publishTimestamp` 和 `source`（npm 包或固定 commit 的 Git 仓库）。

完整的字段规则见 DSH 文档「Plugin indexes」的 Index format reference 一节。
