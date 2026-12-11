# MQTT 联调

先按[部署指南](deployment.md#4-mqtt开发与生产分开)配置私网监听和 ACL。以下按「连接 → 心跳 → 上报 → 控制权」定位问题。

| 观察 | 下一步 |
| --- | --- |
| 服务看不到 `mqtt connected` | 核对服务实际使用的 broker LAN 地址、端口和服务账号；查看本机 `journalctl -u mosquitto -n 30 --no-pager` 的认证或端口错误。 |
| 服务已连接，设备的 MQTT 仍离线 | 在面板查看 Wi-Fi 与 MQTT 诊断；核对网关可达的地址、设备自己的账号和防火墙。只监听 loopback 的 broker 仅供本机开发。 |
| 两端都连上，面板仍显示「待服务」或「本地 待交还」 | 核对两端的主题前缀及 ACL。服务默认每 30 秒发布一次 `{prefix}/hb`，设备必须能订阅它。面板的心跳年龄比 broker 进程状态更能反映服务是否可达。 |
| 飞书状态长期不更新 | 核对设备写、服务读 `state/status` 的权限和最近上报时间。订阅时会收到 retained 旧值；继续观察后续上报。`env` 的 retained 重放不入历史。 |
| 只有控制无效 | 核对服务写 `cmd`、设备读 `cmd`。面板处于本地或待交还时，v1.8 丢弃收到的控制命令；见到「远程 在线」后再发新指令。旧版本按其固件操作。[面板操作](../README.md#在面板用完后交回飞书) |

隔离 broker 上可用受限的观测账号订阅所需主题，对照[主题、QoS 与 retained 表](interface-spec.md#4-mqtt-契约与固件仓库的唯一接口)。对照新消息时区分第一次 retained 重放与后续实时上报。验收断线或失联关机前，须由测试设备旁的操作者确认现场条件。

离线回归无需 broker 或凭据：

```sh
uv run --frozen --extra dev python -m pytest -q tests/test_mqtt_client.py tests/test_service_v12.py
```

以往拓扑与故障结论见[历史索引](history/README.md)。
