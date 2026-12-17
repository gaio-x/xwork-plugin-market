# Xwork · 插件市场（内置插件）

本仓库是「Xwork」插件市场的内置插件仓库，托管内置插件的清单（`manifest.json`）、
市场元数据（`market/index.json` 及其签名）、描述与使用说明（`README.md`），以及由
Xwork 内置插件打包并签名的安装包（`<插件id>-<版本>.zip`）。

## 目录结构

```
.
├── README.md
├── market/
│   ├── index.json              # 市场索引（唯一入口，程序从这里开始读）
│   └── index.json.sig          # 索引的 Ed25519 签名（对 index.json 原始字节签名）
└── plugins/
    └── <插件id>/
        ├── manifest.json       # 插件清单（与 Xwork 内置插件一致）
        ├── README.md           # 描述与使用说明
        └── <插件id>-<版本>.zip  # 安装包（含 manifest.json、backend.py 等实现文件与 signature.json）
```

## 条目组织方式

- **一个插件一个目录**：`plugins/<插件id>/`，目录名、`manifest.json` 的 `id`、索引条目的 `id` 三者必须一致。
  内置插件在 Xwork 源码目录里用短名（如 `plugins/md-tools`），其 `id` 是 `xwork.md-tools`，市场目录按 `id` 命名。
- **插件清单** `manifest.json`：从 Xwork 内置插件的 `manifest.json` 原样同步，是名称、版本、描述、权限、
  扩展点声明的唯一真源（含 `builtin: true`、`manifestVersion`、`namespace`、`engines.xwork`、`entry`、`permissions`、`contributes` 等字段）。
- **使用说明** `README.md`：对应 Xwork 插件详情里的「插件说明」，写清插件做什么、怎么用、提供哪些能力、权限与安全边界。
- **安装包** `<插件id>-<版本>.zip`：用 `tools/publish_plugin.py` 从 Xwork 内置插件目录打包生成，包内包含
  `manifest.json`、入口 `backend.py`、页面/静态资源、`README.md` 与 `signature.json`（对包内「relpath → sha256」清单的 Ed25519 签名）。
- **市场索引** `market/index.json`：列出全部内置插件条目的元数据、下载路径与摘要，客户端从 `main` 分支拉取；
  `market/index.json.sig` 是对索引字节的 Ed25519 签名，客户端用内置受信公钥验签。

## 当前条目

| id | 名称 | 版本 | 分类 | 清单版本 | 权限 | 说明 |
|---|---|---|---|---|---|---|
| `xwork.file-hash` | 文件哈希 | 1.0.0 | 文件处理 | v2 | `fs.read` | 计算文件 MD5 / SHA1 / SHA256 摘要，校验配置包、固件、补丁完整性 |
| `xwork.md-tools` | Markdown 小工具 | 1.0.0 | 示例 | v2 | `fs.read`、`fs.write` | 统计 Markdown 字数、导出 HTML、首页统计卡片 |
| `xwork.sdk-v3-demo` | SDK v3 综合示例插件 | 1.0.0 | 示例 | v3 | `ai.call`、`pm.extend`、`automation.extend`、`ui.inject`、`ui.inject_global` | v3 清单参考实现：面板、流程节点、能力缝、KV 与模型调用 |
| `xwork.text-tools` | 文本工具 | 1.0.0 | 文本处理 | v2 | `fs.read`、`fs.write` | 编码检测、行数/字数统计、Base64 编解码、JSON 格式化、按行去重 |

## 元数据格式（`market/index.json`）

```json
{
  "generated_by": "xwork",
  "catalog": "builtin-plugins",
  "plugins": [
    {
      "id": "xwork.file-hash",
      "name": "文件哈希",
      "version": "1.0.0",
      "description": "计算文件 MD5 / SHA1 / SHA256 摘要。网络运维常用：校验配置包、固件、补丁的完整性，确认传输未损坏或未被篡改。",
      "category": "文件处理",
      "author": "xwork",
      "permissions": ["fs.read"],
      "min_app": "0.1.0",
      "manifest_version": 2,
      "namespace": "hash",
      "builtin": true,
      "manifest": "plugins/xwork.file-hash/manifest.json",
      "readme": "plugins/xwork.file-hash/README.md",
      "download": "plugins/xwork.file-hash/xwork.file-hash-1.0.0.zip",
      "sha256": "e87c93f113a2f4f8106a2319af933838e1986d52c833693b425b1e3752b04332",
      "size": 3175,
      "signature": "signed",
      "publisher": "23c15b347e6c89829047135cafea97e5112b949a9ddd26d71a3010e2d170e373"
    }
  ]
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 插件唯一标识，须与 `manifest.json` 的 `id` 及目录名一致 |
| `name` | 是 | 展示名，取自 `manifest.json` |
| `version` | 是 | 插件自己的语义化版本，与主程序版本无关 |
| `description` | 是 | 条目描述，取自 `manifest.json` 的 `description`，市场列表与搜索使用 |
| `download` | 可安装条目必填 | zip 相对仓库根的路径，如 `plugins/<id>/<id>-<版本>.zip` |
| `sha256` | 可安装条目必填 | zip 文件的 SHA-256，客户端下载后强校验 |
| `size` | 否 | zip 字节数 |
| `signature` / `publisher` | 否 | 包签名状态（`signed` / `none`）与签名公钥，仅展示与审计 |
| `category` | 否 | 分类，市场页按此分组/筛选 |
| `author` | 否 | 发布者 |
| `permissions` | 否 | 申请的权限清单，仅展示；实际授权仍在本机启用时逐项确认 |
| `min_app` | 否 | 最低主程序版本，取自 `engines.xwork`（当前为 `0.1.0`） |
| `manifest_version` | 否 | 清单版本（v2 / v3） |
| `namespace` | 否 | 清单声明的命名空间 |
| `builtin` | 否 | 是否随 Xwork 内置分发，本仓库条目均为 `true` |
| `manifest` | 否 | 条目清单文件相对仓库根的路径 |
| `readme` | 否 | 条目使用说明相对仓库根的路径 |

### 可安装条目与只读清单条目

- 同时具备 `id` / `name` / `version` / `download` / `sha256` 的条目是**可安装条目**：客户端下载 zip 并校验
  `sha256`、包签名与清单后落盘，默认禁用，由用户手动启用并授权。
- 没有 `download` / `sha256`、但带 `builtin: true` 或 `manifest` / `readme` 标记的条目是**只读清单条目**：
  客户端会在市场页展示名称、描述、权限与说明，但不提供下载与安装（`installable: false`）。
- 两者都不满足的残缺条目会被客户端跳过。

## 说明更新方式

1. **描述与基础元数据**：以 Xwork 内置插件的 `manifest.json` 为唯一真源。修改 `name` / `version` /
   `description` / `permissions` 时，同步更新 `plugins/<id>/manifest.json` 与 `market/index.json` 对应条目，
   两处 `description` 保持逐字一致。
2. **使用说明**：直接编辑 `plugins/<id>/README.md`；顶部「版本 / 命名空间 / 权限」行须与 `manifest.json` 一致。
3. **版本升级或代码变更**：重新用 `python tools/publish_plugin.py <Xwork 内置插件目录> --sign-key <私钥hex>`
   打包生成 `<id>-<版本>.zip`，替换 `plugins/<id>/` 下的旧包；同步 `manifest.json` 的 `version`、索引条目的
   `version` / `download` / `sha256` / `size`、`README.md` 顶部版本号；若 `engines.xwork` 变化，同步更新 `min_app`。
4. **新增条目**：新建 `plugins/<id>/manifest.json`、`plugins/<id>/README.md` 与安装包，在 `market/index.json`
   的 `plugins` 数组登记条目（按 `id` 排序）。
5. **移除条目**：删除 `plugins/<id>/` 目录及索引中对应条目。
6. **重新签名**：每次改动 `market/index.json` 后重新生成 `market/index.json.sig`（Ed25519，格式
   `{"pubkey": "...", "sig": "...", "algo": "ed25519"}`，对 `index.json` 原始字节签名）。
   索引须保持 UTF-8 + LF，`.gitattributes` 已对 `market/index.json` 与 `market/*.sig` 关闭行尾转换。
7. **提交前自检**：JSON 合法、`id` / 目录名 / 清单一致、README 与清单元数据一致、每个 zip 的 `sha256` / `size`
   与索引一致且包签名可验；随后提交并推送到 `main`，客户端拉取索引后即生效。

## 客户端读取与展示

- 拉取 `market/index.json`：默认按 gh-proxy.com → ghproxy.net → raw.githubusercontent.com 多镜像降级。
- 校验 `market/index.json.sig`：Ed25519 签名，受信公钥内置于客户端；签名不通过时拒绝使用索引。
- 市场页按 `category` 分组/筛选，支持按名称、`id`、描述搜索；卡片展示名称、分类、版本、描述与权限徽标。
- 内置插件随主程序分发，市场条目通常显示「已安装」；未安装时点「下载」把 zip 存到本机，再用「导入插件」安装。
- 插件详情里的「插件说明」读取插件目录中的 `README.md`。
- 内置插件启用前仍会逐项确认权限，高危权限默认拒绝，启用后才会加载代码。
