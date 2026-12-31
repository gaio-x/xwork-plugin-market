# 本地数据表浏览器（data-studio · v2.1.0）

免配置只读查看本地 SQLite（`.db/.sqlite/.sqlite3`）、CSV、TSV 与 JSON 数据表，运行于 Xwork 独立子进程沙箱。

## v2.1.0 升级亮点

- **自定义文件打开器**：注册 `contributes.editors`，在文件页右键选择「打开方式 → 本地数据表浏览器」一键直达。
- **大文件分块快照**：SQLite 只读快照升级使用 `api.read_bytes_chunk` 按 1MB 分块流式拷贝，避免大文件阻塞内存；子进程内存配额升级至 768 MB。
- **窗内流式 AI 写 SQL**：SQL 查询栏内置「AI 生成 SQL」，流式根据当前表结构生成只读 SQL 并一键填入执行。
- **可取消后台导出 & 沙箱下载**：支持后台导出最多 20,000 行查询结果至运行中心（可随时中止）与 `XworkPlugin.fs.download` 沙箱导出。
