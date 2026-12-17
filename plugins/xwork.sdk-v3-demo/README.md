# SDK v3 综合示例插件（xwork.sdk-v3-demo）

> 版本 v1.0.0 ｜ 清单 v3 ｜ 命名空间 `sdkv3` ｜ 权限 `ai.call`、`pm.extend`、`automation.extend`、`ui.inject`、`ui.inject_global`

## 这个插件做什么

v3 清单的参考实现，集中演示 v3 插件能用的几类能力：自定义流程节点、任务面板与自动化面板、
工具栏菜单按钮、两条示例命令、两个「能力缝」提供者、隔离 KV 与数据目录，以及停用时的零残留清理。

它默认不启用。因为会申请全局注入权限（`ui.inject_global`），并且启用后会在任务页、自动化页
挂上面板与按钮，建议只在照着写 v3 插件时启用对照，看完即停用。

## 怎么用

**启用与授权**：插件页找到「SDK v3 综合示例插件」，启用时逐项确认权限。停用后注入的样式与
属性标记会自动清理，KV 与数据目录保留，便于再次启用时继续查看。

**命令面板**：

- `sdkv3.run_demo`（SDK v3 示例状态）：返回插件 id、流程节点累计运行次数、当前 KV 键列表与数据目录。
- `sdkv3.kv_status`（SDK v3 KV 读写演示）：可选参数 `note`，传入时写入 KV 的 `last_note`（最多 120 字），
  返回当前 `last_note` 与 KV 键列表。

**任务页 / 自动化页面板**：启用后分别出现「SDK v3 · 任务建议」与「SDK v3 · 节点统计」面板，
面板内点「刷新状态」会调用 `sdkv3.run_demo`，显示节点运行次数与 KV 键列表。

**自动化页工具栏**：出现「运行 SDK v3 示例」按钮，点击执行 `sdkv3.run_demo`。

**自动化流程节点**：流程编辑器里新增节点类型「SDK v3 文本摘要」（`sdkv3.summarize`），参数
`mode` 取 `local` 或 `ai`（默认 `local`）。节点统计上游 items 的数量与字段名（最多列出 20 个键），
把累计运行次数写入 KV 的 `flow_runs`，把摘要写入插件数据目录的 `last_summary.json`；
`mode=ai` 时额外调用一次 AI 补全生成一句话概括，结果放在输出的 `ai_text` 字段。

**能力缝**：

- `pm.task.enrich`（`demo-enrich`）：给任务附加 `sdk-v3` 标签与提示文字。
- `automation.node.audit`（`demo-audit`）：对自动化节点审计放行，并附 `sdkv3:<节点类型>` 标签。

## 提供的能力

| 类型 | id / 名称 | 说明 |
|---|---|---|
| 命令 | `sdkv3.run_demo` | 查看示例状态：节点运行次数、KV 键、数据目录 |
| 命令 | `sdkv3.kv_status` | 读写示例 KV：可选 `note` 写入 `last_note` |
| 流程节点 | `sdkv3.summarize`（SDK v3 文本摘要） | 统计上游 items 并写回摘要，支持 `local` / `ai` 两种模式 |
| 面板 | `sdkv3-pm-panel` | 任务页（`pm` 槽位）面板，展示并刷新示例状态 |
| 面板 | `sdkv3-flow-panel` | 自动化页（`automation` 槽位）面板，展示并刷新示例状态 |
| 菜单 | `sdkv3-flow-btn` | 自动化页工具栏按钮「运行 SDK v3 示例」 |
| 注入 | `sdkv3.css` / `sdkv3.js` | 仅在 `pm`、`automation` 页生效；给面板加边框标记与 `data-sdkv3-active` 属性，停用时自动移除 |
| 能力缝 | `pm.task.enrich` / `automation.node.audit` | 任务增强与自动化节点审计示例 |

## 权限与安全

- `ai.call`：仅流程节点 `mode=ai` 时调用一次 AI 补全；`local` 模式不发起任何模型调用。
- `pm.extend` / `automation.extend`：注册任务面板、自动化面板、工具栏菜单与自定义流程节点。
- `ui.inject` / `ui.inject_global`：注入示例 CSS/JS，作用域限定在任务页与自动化页；JS 通过清理回调在停用时删除属性标记。
- 数据只写入插件自己的 KV 与数据目录（`last_summary.json`），插件本身不直接访问网络、不读写工作区文件。

## 文件

以下文件属于插件实现，随 Xwork 主程序内置分发，不在本市场仓库中托管：

- `manifest.json`：v3 插件清单（本仓库保留该清单）。
- `backend.py`：命令、流程节点、能力缝与生命周期回调实现。
- `helpers/summary.py`：包内子目录模块，演示相对导入与摘要统计。
- `panel.html`：任务页 / 自动化页面板页面。
- `inject.css`、`inject.js`：页面注入样式与脚本。
