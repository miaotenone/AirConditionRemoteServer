# 2026-10-27 规范化本地验证

在 Windows 上验证了源码、冻结依赖、构建和发行包。后续主分支整合有[独立验证记录](verification-2026-10-31.md)。

| 当时使用的环境或检查 | 结果 |
| --- | --- |
| 系统 CPython 3.14.3 | 修改前 424 项通过；新增的 12 项测试在实现前失败；完成后 436 项通过。出现一项 lark-oapi 内嵌 protobuf 调用 `utcfromtimestamp()` 的弃用提示。系统已有 lark-oapi 1.7.2 和 pycryptodome 3.23.0。 |
| 冻结的 Python 3.11 开发环境 | 下载初次超时，重试装齐 29 个依赖后，`uv sync --frozen --extra dev --offline` 成功，436 项通过（13.03 秒），无警告。预览输出可解析的 schema 2.0 卡片。 |
| uv 0.12.12 / Ruff 0.14.2 | `uv lock --check --offline` 成功（32 packages）。Lint 通过，37 个 Python 文件格式通过。原生产依赖记录保持一致。 |
| 行为对照 | 原 424 个具名测试均保留，3,238 组纯函数输入的前后输出一致。 |
| 构建和内容 | `uv build --offline` 生成 wheel、sdist。最初 sdist 缺资源，补 `MANIFEST.in` 后重新检查：锁文件、示例配置、部署及文档齐全，排除了运行 `.env` 和 SQLite。CI 增加归档与 wheel 依赖元数据断言。 |
| 安装后的入口 | 初次 3.14 隔离 venv 用 `--no-deps` 可导入纯 API，完整入口因缺 pydantic 未通过。另建 3.11 venv，按 frozen 导出离线安装 21 个生产依赖及 wheel，在仓库外用 `-I` 核对 forms API、lark-oapi 1.7.4、pycryptodome 3.24.1 及 `--print-card`，均通过。 |
| 仓库检查 | 相对链接、CI YAML 结构、`git diff --check` 通过。当时另对 5 份归档资料核对了来源，当前公开说明见[历史索引](history/README.md)。 |

该次验证覆盖本地环境，未触发远端 CI、多版本矩阵、Linux systemd / Mosquitto、飞书或设备端到端验收。未读取真实 `.env` 或数据库内容。
