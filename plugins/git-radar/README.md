# Git 仓库与 CI 动态雷达（git-radar · v2.1.0）

统一追踪 GitHub 与自建 Gitea 仓库的新版本 Release、待处理 Issue/PR 与 CI 构建失败动态，运行于 Xwork 独立子进程沙箱。

## v2.1.0 升级亮点

- **隔离 SQLite 事件库与平滑迁移**：动态缓存升级至每插件隔离 `store.db`（保留最近 300 条，`@api.on_upgrade` 自动迁移 v2.0.0 KV 缓存）。
- **可取消后台同步与灵动岛进度**：同步全部仓库走 `api.run_background` 受管后台任务，同步显示于「运行中心」与顶栏灵动岛进度胶囊，支持随时取消。
- **桌面微件、Ctrl+K 快搜与流式 AI 研判**：新增 2×1 桌面动态雷达小组件、`spotlight.query` 实时搜索直达链接与窗内流式 AI 变更影响分析。
- **权限声明完整对齐**：补全 `feeds.write`（推送信息中心）与 `work.extend`（删除仓库留痕回收站）。
