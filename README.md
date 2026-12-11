# AirConditionRemoteServer

在飞书里给机器人发 `设置卡片`，就能用手机操作 ESP32 空调网关。Python 服务通过飞书长连接接收私聊和卡片点击，经局域网 MQTT 把指令交给网关，网关再发红外。本服务面向一个 owner 和一台网关。硬件、刷机和网关面板操作见 [AirConditionRemoteCTL](https://github.com/miaotenone/AirConditionRemoteCTL)。

## 在飞书里使用

| 想做什么 | 在机器人私聊中操作 |
| --- | --- |
| 打开遥控器 | 发 `设置卡片` 把卡片移到会话底部。`状态` 查看开关、模式、设温、风速和上报时间，`帮助` 查指令。 |
| 控制空调 | 点遥控卡，或发 `开机制冷26度`、`调低两度`、`风速最大`、`关机`。设温范围为 16–30℃。`制冷26度` 只改模式和设温。 |
| 保存或预约一组设定 | 发 `预设`，在卡上新建、编辑或点名字套用。只有套用才执行；定时在今天稍后就预约一次，无定时或时间已到则立即执行。 |
| 查看天气建议 | 发 `天气`。可在建议卡上点「立即执行」或「忽略」。室温已合适时跳过控制；执行时可能采用服务最近缓存或重新计算的建议。 |
| 设置夜间控温 | 发 `夜间` 打开设置卡，保存时间段和目标室温。`开夜间`、`关夜间` 切换，`夜间状态` 查询。飞书手动操作后，闭环让位 30 分钟。 |
| 查看房间温湿度 | 发 `当前` 查最近记录，或发 `今夜`、`一天`、`一周`、`全部`。`历史` 默认看当天，从服务主机本地零点起算。少于两个图点时，文字查询只返回摘要。 |

### 在面板用完后交回飞书

**网关 v1.8** 从首页的「控制」页长按 `OK` 返回，或退出工具中的「空调设置」，就会请求交还。进出页面均不发红外，最后的设定会保留。从单项编辑返回设置列表仍由本地控制。浏览轮播、诊断或配网无需接管。

- **面板显示「远程 在线」**：Wi-Fi、MQTT 和服务心跳均已就绪，可以从飞书发送一条新指令。
- **显示「本地 待交还」**：退出时有链路未就绪。已保存的请求可跨重启，三者恢复后自动交还。等待期间重新进入控制页会取消这次请求。普通「本地」状态会持续到退出控制页或在工具中恢复远程。
- **卡片显示在线，操作却没生效**：先看网关面板。本地接管和待交还期间，网关丢弃收到的远程指令。MQTT 没有上报控制权字段，飞书服务看不到归属。卡片的「在线」、文字回执和状态都不能证明实机执行。

**较旧固件请按对应版本说明恢复远程控制**，部分版本需要在工具中手动确认。网关的交还流程与服务的失联关机恢复是两件事。[接口与恢复边界](docs/interface-spec.md#44-时间与恢复边界)

## 首次安装

准备一台能访问飞书的 Linux 主机（例如 Debian 12 的树莓派或 WalnutPi）、Python 3.10+、[uv](https://docs.astral.sh/uv/getting-started/installation/) 和已刷好固件的网关。主机与网关须能访问同一个 MQTT broker；ESP32 使用 2.4 GHz Wi-Fi。已有服务或数据库请先核对原工作目录和 `DB_PATH`。[现有部署迁移](docs/deployment.md#6-从旧个人目录部署迁移)

1. **安装服务并离线预览卡片。** 在主机上建立虚拟环境。Debian 可先用 `sudo apt-get install git python3 python3-venv` 安装系统依赖，安装 uv 后执行：

   ```sh
   git clone https://github.com/miaotenone/AirConditionRemoteServer.git
   cd AirConditionRemoteServer
   uv sync --frozen --no-dev --python /usr/bin/python3
   .venv/bin/python -m app.main --print-card
   ```

   预览应输出 schema `2.0` 的卡片 JSON，无需凭据。Windows 预览可用 `uv sync --frozen` 和 `uv run --frozen python -m app.main --print-card`。

2. **建飞书机器人。** 按清单创建自建应用，开启机器人，准备 App ID、App Secret，配置长连接、消息事件和卡片回调并发布。若控制台要先建立连接，先完成下面两步再回来保存。[飞书配置与 owner 绑定](docs/feishu-setup.md)

3. **连接网关和 broker。** 已有 broker 时，给服务和设备各配一个账号，按主题分配读写权限。新装 Mosquitto 可用仓库中的私网 listener 和 ACL 模板。网关从面板查看配网热点信息，在配网页填写 Wi-Fi 与 MQTT 地址、端口、设备账号及主题前缀。默认前缀 `ac` 必须与服务、ACL 一致。[MQTT 安装与配置](docs/deployment.md#4-mqtt开发与生产分开)

4. **填写服务配置并启动一个前台实例。** 从仓库根目录执行 `test -f .env || cp .env.example .env`、`chmod 600 .env`，用编辑器按下表填写，再运行 `.venv/bin/python -m app.main`。`.env` 使用 UTF-8 无 BOM；进程环境优先于文件。预约和夜间窗口按主机本地时区计算。

   | 配置项 | 填写内容 |
   | --- | --- |
   | `FEISHU_APP_ID`、`FEISHU_APP_SECRET` | 同一飞书应用的 `<APP_ID>`、`<APP_SECRET>` |
   | `OWNER_OPEN_ID` | 本人在该应用下的 `<OWNER_OPEN_ID>`。首次可保留 `OWNER_OPEN_ID=` 用本人私聊识别。 |
   | `MQTT_HOST`、`MQTT_PORT` | `<BROKER_LAN_IP>` 和监听端口（通常为 `1883`）。仅监听 LAN 时，本地服务也填 LAN 地址。 |
   | `MQTT_USER`、`MQTT_PASS`、`MQTT_PREFIX` | 服务自己的 `<SERVICE_MQTT_USER>`、`<SERVICE_MQTT_PASSWORD>` 及共用前缀 |
   | `DB_PATH` | 默认 `ac-bot.sqlite3`，相对工作目录。保留此库可保留预设、预约、设置和历史。 |

5. **确认两条连接和首张卡。** 在本机日志分别确认 `mqtt connected` 和 SDK 的 WebSocket 连接成功提示。`service up` 只说明进程已启动。owner 留空时，先私聊发一句话，从本机 `ignoring event from non-owner` 记录中核对本人的 ID，按 `Ctrl+C` 停止，填好 owner 后重启。再私聊发 `设置卡片`、`状态`，核对设备上报时间，并在面板查看服务心跳和控制权。

前台联通后，常驻运行可选[沿用当前目录的 systemd 安装](docs/deployment.md#沿用前台验证过的目录)，或[专用账号与数据库目录](docs/deployment.md)。先停前台实例；更改 `.env` 或服务环境文件后重启对应实例。

## 常见问题

| 现象 | 先查哪里 |
| --- | --- |
| 收不到机器人回复 | 确认应用已发布、本人在可用范围，长连接收到 `im.message.receive_v1`，`OWNER_OPEN_ID` 属于该应用。只有 `设置卡片` 有效时，检查 `TEXT_CONTROL_ENABLED`。[飞书配置](docs/feishu-setup.md) |
| 收到卡片，点按钮没反应 | 检查已订阅并发布 `card.action.trigger`。有点击回调时，再分辨 owner 校验、卡片更新失败和设备未确认。[飞书联调](docs/feishu-bringup.md) |
| 服务运行，设备离线或持续「待交还」 | 看面板 Wi-Fi、MQTT、心跳三项。核对 broker 的 LAN 监听、防火墙、两套凭据和前缀，特别是服务写 `hb`、设备读 `hb` 的 ACL。[MQTT 联调](docs/mqtt-bringup.md) |
| 卡片显示「未确认」或实际空调没变 | 先对照面板控制权和最新上报，再查发布失败、红外码组及发射方向。网关缓存的是自己发过的设定，原装遥控器的操作不会自动同步。 |
| 重启后预设或历史不见了 | 核对进程工作目录、实际 `DB_PATH` 和数据库目录写权限；保留原库及一致备份。[迁移步骤](docs/deployment.md#6-从旧个人目录部署迁移) |

开发、测试和打包见[开发指南](docs/development.md)。协议字段和默认值见[接口规格](docs/interface-spec.md)。另见[历史验收与复盘](docs/history/README.md)、[变更记录](CHANGELOG.md)、[贡献指南](CONTRIBUTING.md)、[安全说明](SECURITY.md)和[许可证](LICENSE)。
