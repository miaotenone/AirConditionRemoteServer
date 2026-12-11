# 配置飞书自建应用

本服务从主机主动连接飞书。只需出站网络，无需公网 IP、回调 URL 或内网穿透。初次安装结合 [服务启动步骤](../README.md#首次安装) 操作。

## 建应用并订阅事件

1. 在飞书开放平台创建企业自建应用，添加并启用「机器人」能力。从「凭证与基础信息」取得同一应用的 App ID 和 App Secret，分别填入 `FEISHU_APP_ID`、`FEISHU_APP_SECRET`。[飞书开放平台](https://open.feishu.cn/app)
2. 在「权限管理」配置消息权限 `im:message`、`im:message:send_as_bot` 和 `im:message.p2p_msg:readonly`，供机器人接收单聊消息、发送和回复消息。
3. 在「事件与回调」选「使用长连接接收」。**事件**添加「接收消息」`im.message.receive_v1`；**回调**添加新版「卡片回传交互」`card.action.trigger`。缺少前者收不到文字，缺少后者能发卡但按钮无响应。
4. 创建版本并发布，将可用范围限制到本人，按租户要求完成审批。变更订阅、权限或菜单后，保存并发布新版本。如果控制台提示应用尚未建立长连接，先填好凭据、启动服务，再回控制台保存并发布。

## 绑定唯一 owner

`open_id` 属于特定应用。在另一个机器人或示例里取得的 ID 无法用于本应用。

1. 保留配置项 `OWNER_OPEN_ID=`。该项必填，整行删除会导致启动时缺字段。限制应用可用范围，启动一个服务实例。
2. 本人私聊机器人发一句话。本机日志中找 `ignoring event from non-owner '<OWNER_OPEN_ID>'`。这是日志格式示意；使用本人刚发送的那条消息对应的真实值。尚未绑定时，正常的私聊消息只记录、不回复。
3. 写回 `OWNER_OPEN_ID=<OWNER_OPEN_ID>` 并重启服务。私聊发 `设置卡片` 应收到遥控卡，再发 `状态` 应得到文字回执。

也可使用本应用的租户令牌，通过通讯录 `POST /open-apis/contact/v3/users/batch_get_id?user_id_type=open_id` 按邮箱查询，需配置相应通讯录权限与可见范围。日志识别方式无需这组权限。

## 检查消息与卡片

| 现象 | 检查 |
| --- | --- |
| 连接失败或提示 `invalid app_id` | 核对同一应用的凭据、配置文件路径、UTF-8 无 BOM 编码及有效进程环境。确认 SDK 报告 WebSocket 已连接。 |
| 连接成功但收不到文字 | 核对消息事件、发布版本、可用范围、机器人能力及 owner。确认只有预期服务实例连接此应用。 |
| 能收文字但发不出卡片或文字回执 | 核对发送权限与版本，查看本地 `send_card failed` 或 `reply_text failed` 的错误码。原消息已撤回会导致回复失败，控制请求可能已提交。 |
| 收到卡片但按钮无响应 | 依次核对新版卡片回调、是否收到 `card action from`、operator 与 owner 是否匹配。出现 `matched no known shape` 时可记 SDK 版本和缺少的字段名，公开反馈前去掉完整载荷与标识。 |
| 只能使用卡片，普通短句都被忽略 | 检查 `TEXT_CONTROL_ENABLED`，默认 `true`。设为 `false` 时仍可用 `设置卡片`。 |

服务在 `EventDispatcherHandler.builder` 上注册 `register_p2_im_message_receive_v1` 和 `register_p2_card_action_trigger`。卡片采用 JSON 2.0，按钮携带 `action.value`，下拉返回 `action.option`，表单提交带 `action.form_value`。新版事件从 `event.operator.open_id`、`event.context.open_chat_id` 和 `event.context.open_message_id` 识别操作者和卡片，适配器也兼容平铺字段。点击回调返回 `P2CardActionTriggerResponse({})`，服务在后台更新卡片。[飞书适配代码](../app/feishu_client.py) · [联调步骤](feishu-bringup.md)

排查 OpenAPI 错误时，发卡对应 `POST /im/v1/messages`（`interactive`），更新卡片对应 `PATCH /im/v1/messages/:message_id`，文字回执对应 `POST /im/v1/messages/:message_id/reply`（`text`，`content` 为 JSON 字符串）。

## 可选的机器人自定义菜单（原 §13）

在「机器人 → 机器人自定义菜单」启用悬浮菜单，进入编辑态后建分组，再添加子菜单。子项响应动作选**发送文字消息**，显示名即发给机器人的文字。菜单和手动输入走同一条处理路径。

| 分组 | 子菜单显示名（各自为一项） |
| --- | --- |
| 卡片 | `设置卡片`、`状态` |
| 模式 | `自动`、`制冷`、`除湿`、`送风`、`制热` |
| 风速 | `自动风`、`低风`、`中风`、`最大风` |
| 开关 | `开机`、`关机` |
| 其他 | `帮助`、`预设`、`夜间`、`天气`、`历史` |

若只看到名称，先点编辑图标并选中具体子项。首次添加子项时，控制台的「新建并转移」可能把原名称移到子项，记得补回分组名称。新建子项的默认动作可能是跳转链接，逐项改为发送文字。保存并发布后，用飞书 7.22 或更新版本先点 `状态` 确认菜单路由。

管理员也可用 `python scripts/feishu_menu.py` 对照已发布版本的菜单。默认模式联网读取并显示差异，`--show` 输出远端菜单，`--apply` 写入。控制台配置无需给机器人额外的菜单管理权限。[菜单脚本](../scripts/feishu_menu.py)

| 菜单 API（路径相对于 `/open-apis`） | 数据形状与权限 |
| --- | --- |
| `GET /application/v6/applications/:app_id/app_versions` | 读已发布版本的 `ability.bot.bot_menus`。节点平铺，由 `menu_id`、`parent_menu_id`、`sort` 表达分组和顺序。核对 `application:application:self_manage`。 |
| `PATCH /application/v7/applications/:app_id/ability` | `bot` 中含 `enable`、`bot_menu_enable`、`bot_menu_display_strategy`、`bot_menus`。数组最多 10 个顶级项，子项按显示顺序放在 `children`。`menu_content_type` 取 `3` 表示分组、`4` 表示发送文字。写入缺权时核对 `application:application:patch`。 |
