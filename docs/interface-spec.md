# 飞书服务与 ESP32 网关接口规格

## 1. 适用范围

一个飞书自建应用、一个 owner 私聊、一台网关。服务管理卡片、预设、预约、天气建议和夜间闭环；红外、面板接管、影子状态持久化及失联关机由网关负责。本文保留章节编号，便于对照代码和早期设计。

## 2. 数据流

飞书文字或卡片点击 → 服务校验 owner、解析动作 → MQTT broker → 网关检查控制权并发送红外。网关将设定与连接状态回报给服务，服务更新卡片。实体遥控器改变空调后，网关无法读取实机设定。

## 3. 实现

Python 3.10+，`lark-oapi` 出站长连接，`paho-mqtt` 与 broker 异步通信，SQLite 保存卡片映射、已处理消息、预设、预约、设置及环境历史。依赖版本以 [uv.lock](../uv.lock) 为准。[模块导航](development.md)

## 4. MQTT 契约（与固件仓库的唯一接口）

### 4.1 主题和投递

各主题均为 `{prefix}/<主题>`，默认前缀 `ac`。以下是服务与 v1.8 网关的约定。有效 QoS 受发布和订阅双方限制。[服务 MQTT 适配器](../app/mqtt_client.py) · [固件 MQTT 实现](https://github.com/miaotenone/AirConditionRemoteCTL/blob/main/src/net_mqtt.cpp)

| 主题 | 发布端 → 订阅端 | 发布 QoS | 订阅 QoS | Retained |
| --- | --- | ---: | ---: | --- |
| `cmd` | 服务 → 网关 | 1 | 0 | 否 |
| `hb` | 服务 → 网关 | 0 | 0 | 否 |
| `state` | 网关 → 服务 | 0 | 1 | 是 |
| `status` | 网关正常上线或主动报告离线 → 服务 | 0 | 1 | 是 |
| `status` | broker 代网关发布离线遗嘱 → 服务 | 1 | 1 | 是 |
| `env` | 网关 → 服务 | 0 | 1 | 是 |
| `event` | 网关 → 服务 | 0 | 1 | 否 |

### 4.2 字段与载荷

| 主题 | JSON 示例 | 语义 |
| --- | --- | --- |
| `cmd` | `{"mode":1,"temp":24}` | 只传本次要设的字段。远程模式收到可识别字段就按完整设定发红外并安排上报，同值也可重发。空对象或全未知字段只回状态。 |
| `state` | `{"online":true,"power":1,"mode":1,"temp":24,"fan":0,"brand":16}` | 网关上报的完整影子。`brand` 为网关红外码组。服务只用四项空调设定匹配指令。网关约每 30 秒重报。 |
| `status` | `{"online":false}` | `true` 表示网关已连 broker，`false` 表示报告离线或遗嘱。没有控制权字段。 |
| `env` | `{"temp":26,"humidity":55,"ok":true}` | DHT11 室温（℃）、相对湿度（%）、本次读取有效性。网关约每 30 秒发布。 |
| `hb` | `{"ts":1700000000}` | 服务心跳，默认每 30 秒发布。网关按本地单调时钟记录到达时间。 |
| `event` | `{"type":"failsafe_off","ts":1700000000,"prev":{"power":1,"mode":1,"temp":24,"fan":0}}` | 失联保护动作前的影子。`ts` 是事件发布时刻的 Unix 秒。 |

`power` 为 0 关、1 开；`mode` 为 0 自动、1 制冷、2 除湿、3 送风、4 制热；`temp` 为 16–30℃；`fan` 为 0 自动、1 低、2 中、3 高。服务在发送前夹取范围。`brand` 由网关配置，飞书不提供修改入口。

服务忽略 retained `env` 的订阅重放和 retained `event`。`ok=false`、超出合理范围和超过 10 分钟的旧读数均不用于新的历史采样；默认每 5 分钟记录一个有效读数。`state` 的 retained 重放会被当作一次到达，卡片上的更新时间取自服务收到消息的时刻。

### 4.3 指令确认与控制权

发布成功仅表示 MQTT 客户端接收了发布请求。服务等待 `state` 的 `power/mode/temp/fan` 与期望设定一致才清除待确认标记。协议没有命令序号、控制权字段或空调实机回执；周期上报也可能匹配。

**v1.8 面板交还由网关执行。** 确认进入首页「控制」或工具「空调设置」后，本地接管会拒绝远程命令并暂停服务失联关机。退出这些实际控制页时，Wi-Fi、MQTT、服务心跳均健康就自动交还，保留最后设定。退出单项编辑仍留在设置列表。若退出时链路不健康，网关保存「本地 待交还」，恢复联系后自动交还。保存成功的请求跨重启有效。等待期间重新进入控制页并成功保存本地状态，会取消交还。若面板提示「保存失败 控制权未变」，以面板最终显示的归属为准。

服务侧无法查询或切换这一归属。等待期间收到的远程命令被网关丢弃，待面板显示「远程 在线」后再发新指令。仅浏览菜单和诊断不会接管。旧固件按其版本说明恢复远程。[网关面板操作](../README.md#在面板用完后交回飞书)

### 4.4 时间与恢复边界

- **远程保护。** 网关至少建立一次健康联系后才武装保护。Wi-Fi 或 MQTT 持续断开，距最后健康联系约 300 秒发送一次关机帧；若仅停止心跳，要先经过约 90 秒的心跳有效期，合计约 390 秒。实际时刻受主循环调度影响。
- **事件恢复。** 联系恢复后，已校时的网关尝试发送 `failsafe_off`。服务要求事件为非 retained、数值 `ts` 不小于 `1000000000` 且按服务时钟不早于 600 秒前；当前校验没有未来时间上限。仅 `prev.power` 为 1 且可解析时才排队恢复之前的设定。
- **持久性和顺序。** 成功保存的关机影子可跨重启。待报事件在 RAM 中，网关重启或切换控制模式可使其丢失。网关启动或交还本身不发开机帧。恢复事件与随后用户命令没有共同顺序号，恢复可能覆盖较新的意图。
- **服务时钟。** 服务确认超时使用单调时钟。预约、历史窗口、心跳发送间隔和事件年龄使用主机本地时间或墙钟，部署时核对时区与校时。

## 5. 飞书交互

### 5.1 会话和卡片

`设置卡片` 先发送新遥控卡、切换 owner 的卡片映射，再尝试撤回旧卡；撤回失败则尝试把旧卡改成迁移提示。普通控制和状态查询复用当前遥控卡，没有映射时补发。`OWNER_OPEN_ID` 与发送人的 `open_id` 精确匹配，部署时只向本人开放机器人私聊。每种功能卡有自己的映射。

### 5.2 动作格式

遥控按钮 `action.value` 为 `{"a":"temp_step","v":1}` 这类对象。支持 `power`、`mode`、`temp`、`temp_step`、`fan`、`refresh`。下拉框通过字符串 `action.option` 返回 16–30 间的整数温度。预设和设置表单读取 `action.form_value`，历史窗口等界面动作单独分派。[归一化实现](../app/actions.py)

### 5.3 遥控器布局

状态区显示设定、连接、更新时间和确认提示。关机时仅禁用模式、温度和风速控件。开关机和刷新仍可点击，文本路径也可预设下次开机所用的参数。

### 5.4 卡片 JSON

使用 schema `2.0`、`config.update_multi=true` 和按钮 `behaviors` 回调。运行 `uv run --frozen python -m app.main --print-card` 可导出完整的当前遥控器示例。[卡片构造](../app/cards.py) · [卡片 2.0 结构](https://open.feishu.cn/document/feishu-cards/card-json-v2-structure) · [按钮组件](https://open.feishu.cn/document/feishu-cards/card-json-v2-components/interactive-components/button)

### 5.5 点击和确认时序

回调先应答，耗时更新留在回调返回后。服务对点击作乐观更新，连续动作默认在最后一次输入后 400 ms 合并为一条 `cmd`，相对调温逐步累加。排队时清确认时限；合并为空则清待确认标记。对非空命令，发布尝试后开始默认 5 秒计时，发布失败也计时。超时未匹配显示「未确认」。

### 5.6 文字控制

`message_id` 持久化去重，平台重投一次消息只处理一次。用户主动发两条相同消息则分别处理。问句、帮助、否定和体感描述有各自回执；只有解析出的控制动作进入和卡片相同的队列。`状态` 查询设定，`当前` 查询环境历史。设 `TEXT_CONTROL_ENABLED=false` 后，普通短句不参与解析，仍可用 `设置卡片`。[指令示例](../README.md#在飞书里使用) · [解析设计](superpowers/specs/2026-10-13-feishu-text-control-design.md)

## 6. 状态缓存

`AcState` 保存四项空调设定，`Presence` 保存在线标记和最近一次 `state` 的到达时间。收到 `status` 刷新在线标记，收到 `state` 时也标在线。在线且距上次状态超过默认 90 秒，卡片提示「状态可能过期」。[状态处理](../app/state.py)

## 7. 配置项

| 环境变量 | 默认或要求 |
| --- | --- |
| `FEISHU_APP_ID` / `FEISHU_APP_SECRET` / `OWNER_OPEN_ID` | 必填；首次识别 owner 时保留空值行 |
| `MQTT_HOST` / `MQTT_PORT` / `MQTT_PREFIX` | `127.0.0.1` / `1883` / `ac` |
| `MQTT_USER` / `MQTT_PASS` / `MQTT_CLIENT_ID` | 前两项默认空；客户端 ID 默认 `ac-bot`，每个在线客户端应唯一 |
| `LOG_LEVEL` / `FEISHU_LOG_LEVEL` / `FEISHU_TIMEOUT_S` | `INFO` / `INFO` / `5` 秒；SDK 的 `DEBUG` 会记录原始流量 |
| `TEXT_CONTROL_ENABLED` / `DB_PATH` | `true` / `ac-bot.sqlite3`（工作目录下） |
| `DEBOUNCE_MS` / `CONFIRM_TIMEOUT_S` / `STALE_AFTER_S` | `400` 毫秒 / `5` 秒 / `90` 秒 |
| `HB_INTERVAL_S` / `DHT_RECORD_S` | `30` 秒 / `300` 秒 |
| `WEATHER_DEFAULT_PUSH` / `WEATHER_LAT` / `WEATHER_LON` | `17:00`；经纬度默认空，按出口 IP 定位。可显式设置一对坐标。 |
| `NIGHT_DEFAULT_START` / `NIGHT_DEFAULT_END` / `NIGHT_DEFAULT_TARGET` | `23:00` / `07:00` / `26` ℃；已在卡中保存的用户设置优先 |

[配置实现](../app/config.py) · [本地配置模板](../.env.example) · [systemd 配置模板](../deploy/ac-bot.env.example)

## 8. 部署与运维

常驻运行、broker 监听、ACL 和数据库迁移见 [Linux 部署指南](deployment.md)。

## 9. 模块与测试

模块职责、离线回归、锁文件和发行包检查见[开发指南](development.md)。

## 10. 错误处理

MQTT 在后台重连。服务检查客户端连接与心跳发布结果，持续异常约 120 秒后尝试通知 owner，并重建 MQTT 客户端。飞书 OpenAPI 调用抛异常重试一次，API 返回明确拒绝则记录错误。非 owner 的正常消息不回复。[MQTT 联调](mqtt-bringup.md) · [飞书联调](feishu-bringup.md)

## 11. 验收

安装者可从[首次安装](../README.md#首次安装)完成卡片预览、私聊和状态查询。以往联调结论见[历史索引](history/README.md)。

## 12. 早期设计决策

v1 选定单用户私聊、一台网关、出站长连接和温度步进键加下拉选择。多会话白名单、每个房间独立主题前缀曾列为扩展设想。v1.1 加入中文规则解析，体感描述只给建议。后续版本增加预设与单次预约，生产部署采用私网监听、账号和 ACL。[文字控制决策](superpowers/specs/2026-10-13-feishu-text-control-design.md) · [预设、天气和 DHT11 设计记录](superpowers/specs/2026-10-15-presets-weather-dht11-design.md)
