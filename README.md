# Xwork 官方插件市场

本地优先桌面工作台 **Xwork（v2.0.0+）** 的官方在线插件市场数据仓库。所有插件包与市场索引均采用 **Ed25519** 签名与 **SHA-256** 完整性校验，并在 Xwork 主程序内开箱直连。

## 官方插件清单（v2.0.0 · 需 Xwork >= 2.0.0）

| 插件 | ID | 分类 | 分发形态 | 核心能力 |
|---|---|---|---|---|
| **信息中心** | `info-hub` | 效率与信息 | 随包内置 + 市场同步 | 本地优先的外部信息源聚合与阅读台，支持 RSS/Atom、JSON Feed、本地 Webhook 与插件推送，一键转为任务、问题单或入库笔记 |
| **服务巡检** | `service-watch` | 运维与监控 | 随包内置 + 市场同步 | 本地静默拨测 HTTP/HTTPS、TCP 端口与 TLS 证书到期状态；异常自动推送至信息中心与通知中心，并贡献自动化画布节点 |
| **剪贴板与片段库** | `clip-snippets` | 效率与信息 | 官方市场按需安装 | 本地剪贴板历史归档与参数化运维/开发片段库，支持 `{{变量:默认值}}` 即时填参复制与凭据自动脱敏 |
| **本地数据表浏览器** | `data-studio` | 数据与开发 | 官方市场按需安装 | 免配置查看本地 SQLite、CSV、TSV 与 JSON 数据表，支持只读 SQL 查询、字段统计、CSV 导出与 AI 辅助写 SQL |
| **Git 仓库与 CI 动态雷达** | `git-radar` | 数据与开发 | 官方市场按需安装 | 追踪 GitHub 与自建 Gitea 仓库的新版本 Release、开放 Issue/PR 与 CI 失败告警，自动汇聚至信息中心 |

## 安装与使用

1. 启动 **Xwork v2.0.0+**，打开底部 Dock 或应用总览中的 **「插件」** 窗口。
2. 切换至 **「插件市场」** 页签，点击目标插件右侧的 **「下载安装」**（自动完成下载、Ed25519 验签与 SHA-256 核验）。
3. 切回 **「已安装」** 页签，审阅权限声明后点击 **「启用」**，即可从应用总览打开插件功能窗口或右键固定到 Dock。

## 开发与合规要求（v2.0.0+）

- **Manifest v3 + 版本约束**：功能窗口插件须声明 `"manifestVersion": 3` 与 `"engines": { "xwork": ">=2.0.0" }`。
- **macOS 27 视觉与交互统一**：窗口 HTML 须引入 `/web/styles/plugin-base.css` 与 `/web/plugin-ui-sdk.js`，使用 Design Token 与 `data-surface` 底面语义槽，零字面色值，禁止调用浏览器原生 `alert/confirm/prompt`（统一走 `XworkPlugin.ui.confirm()` / `openSheet()` / `toast()`），自动实时同步主程序明暗主题、8 套强调色、高对比度、密度、缩放、圆角、动效与低耗设置。
- **完整自包含开发文档**：可在 Xwork「插件 → 插件开发说明」中直接在线阅读并一键下载最新 `.md` 指南。

## 仓库结构

```text
market/
├── index.json         # 官方插件目录索引（UTF-8 / LF）
└── index.json.sig     # 索引 Ed25519 签名
plugins/
└── <plugin-id>/
    ├── manifest.json  # 插件清单快照
    ├── icon.svg       # 插件矢量图标
    ├── README.md      # 插件说明
    └── <id>-2.0.0.zip # 含包内 signature.json 的签名安装包
```
