# Git 仓库与 CI 动态雷达（git-radar）

本地优先的 GitHub 与自建 Gitea 仓库追踪器，把上游依赖新版本发布、项目待处理 Issue/PR 与 CI 构建失败事件直接汇聚到 Xwork 工作台。

## 核心能力

- **多平台仓库订阅**：支持同时监控 GitHub 公共/私有仓库及自建 Gitea 实例（`https://<host>/api/v1`）。
- **三类核心事件追踪**：按仓库自由开关 Release 发布、开放 Issue/PR 与 GitHub Actions CI 失败监测。
- **信息中心深度融合**：后台每 10 分钟静默轮询一次（亦支持 `Alt+R` 一键手动同步），新动态自动通过 `external_id` 去重推送至 Xwork「信息中心」与桌面通知中心，CI 失败标记为 `alert` 告警级别。
- **令牌加密隔离**：GitHub / Gitea Token 均采用设置页 `secret` 字段经 Windows DPAPI 加密存储，绝不明文落盘或暴露给前端。
- **AI 研判助手**：一键总结最新 Release 破坏性变更、CI 失败原因或生成周报草稿。

## 权限说明

- `ui.inject`：挂载独立「Git 仓库与 CI 动态雷达」功能窗口。
- `network`：用于请求配置的 GitHub 或 Gitea API（可在授权弹窗细化到指定域名，如 `api.github.com`）。
- `ai.call`（可选）：仅在手动呼出 AI 助手时启用。
