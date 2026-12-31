# 剪贴板与片段库（clip-snippets · v2.1.0）

本地剪贴板历史归档与可参数化运维/开发常用片段库，运行于 Xwork 独立子进程沙箱。

## v2.1.0 升级亮点

- **系统剪贴板受控直连**：使用 `XworkPlugin.clipboard.writeText / readText` 真打通系统剪贴板，自动尊重密码箱 30 秒剪贴板保护期。
- **Ctrl+K 全局快搜复制**：接入 `spotlight.query` 能力缝，在任意界面按 `Ctrl+K` 搜索片段直接一键复制。
- **隔离 SQLite 存储与平滑迁移**：剪贴板历史升级至每插件隔离 `store.db`（`@api.on_upgrade` 自动迁移 v2.0.0 KV 历史）。
- **窗内流式 AI 模板化**：一键将硬编码命令流式改写为 `{{变量:默认值}}` 通用运维模板。
- **沙箱安全导出**：片段库 JSON 导出升级走 `XworkPlugin.fs.download`。
