# 集群表演无人机 航测数据 MQTT 上报 · 外部接入指南

> 适用版本：airshow 3.3.4 及以上　|　面向：外部数据平台 / 大屏 / 监控系统的开发与运维
> 更新日期：2026-12-21

---

## 1. 概述

集群表演无人机地面站通过 **MQTT 3.1.1** 向外部系统上报航测数据（遥测、事件、集群聚合、健康状态）。

关键特性：

- **单向 PUBLISH**：地面站只发布、不订阅。外部系统只需作为 MQTT 订阅方接入。
- **标准协议**：MQTT 3.1.1，默认明文 1883 端口；可选用户名/密码认证。
- **JSON 载荷**：所有 payload 均为 UTF-8 编码的 JSON 对象。
- **无假值口径**：没有真实数据源的字段一律为 `null`，不会填 0 或占位值。
- **断线补发**：地面站与 broker 重连后，自动补发最近一段遥测（带 `replay: true` 标记）。

## 2. 连接与启用

地面站支持**配置文件加载** MQTT 服务器参数：启动时自动读取 **exe 同目录的 `mqtt.json`**（`--mqtt-conf PATH` 可显式指定其他路径）。优先级：**命令行参数 > 配置文件 > 内置默认**（三者都没有时 MQTT 保持禁用）。

### 2.1 配置文件 mqtt.json

```json
{
  "enabled": true,
  "host": "81.69.248.210",
  "port": 1883,
  "user": "user002",
  "pass": "phy12345678",
  "prefix": "",
  "show_id": 20260914,
  "env": "sim",
  "telemetry_hz": 1.0,
  "will": false
}
```

| 字段 | 默认值 | 说明 |
|---|---|---|
| `enabled` | 写了 `host` 且未写此字段时自动为 `true` | 是否启用 MQTT 上报 |
| `host` / `port` | — / `1883` | broker 地址与端口 |
| `user` / `pass` | 空 = 匿名 | broker 认证 |
| `prefix` | 空 | 可选 topic 前缀（共享 broker 隔离，如 `test/`） |
| `show_id` / `env` | `20260914` / `sim` | 编入 topic 的场次编号与环境标识 |
| `telemetry_hz` | `1.0` | 单机 telemetry 上报频率（0.1–20，越界自动钳位） |
| `will` | `false` | LWT 遗言开关。部分 broker 会在连接时对 will topic 做 ACL 检查，不通过直接断连（实测 81.69.248.210 即此行为），故默认关闭；确认 broker ACL 放行后可改 `true` 启用离线遗言通知 |

- 配置文件不存在 → MQTT 禁用（保持旧行为），日志提示。
- 配置文件 JSON 解析失败 → **忽略该文件并记错误日志**（不静默吞配置错）。
- 临时关闭上报：命令行加 `--no-mqtt`（优先级高于配置文件的 `enabled`）。

### 2.2 命令行参数（覆盖配置文件）

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--mqtt-host HOST` | 配置文件 | broker 地址。**填了强制启用** |
| `--mqtt-port PORT` | `1883` | broker 端口 |
| `--mqtt-user U` / `--mqtt-pass P` | 配置文件 | 认证 |
| `--mqtt-prefix PREFIX` | 配置文件 | topic 前缀 |
| `--mqtt-conf PATH` | exe 同目录 `mqtt.json` | 配置文件路径 |
| `--mqtt-hz HZ` | `1.0` | 单机 telemetry 上报频率，可配 0.1–20 Hz |
| `--no-mqtt` | — | 本次运行禁用 MQTT（优先于配置文件） |
| `--show-id ID` / `--env ENV` | `20260914` / `sim` | 编入 topic |

示例（真机演出接入外部 broker）：

```bash
airshow-qemu-rs.exe --n 6 \
  --mqtt-host mqtt.example.com --mqtt-port 1883 \
  --mqtt-user observer --mqtt-pass **** \
  --show-id 20261225 --env field
```

> ⚠️ 当前版本仅支持明文 TCP（无 TLS）。若 broker 强制 TLS，请在网络层做代理/隧道终结，或在部署方案中与数据基站团队确认。

## 3. Topic 规范

```
[prefix/]cluster/{show_id}/{env}/{slot}/{kind}
```

| kind | 内容 | QoS | 频率 | retain |
|---|---|---|---|---|
| `telemetry` | 单机航测遥测 | 0 | 默认 1 Hz（`--mqtt-hz` 可配） | 否 |
| `event` | 单机关键事件 | 1 | 事件驱动 | 否 |
| `fleet` | 全队聚合快照 | 1 | 1 Hz | 否 |
| `health` | 地面站健康心跳 | 1 | 1 Hz | **是**（新订阅者立即收到最后状态） |

- `slot`：机位号（0 起）。`fleet` 与 `health` 固定挂在 `slot=0`。
- 例：`cluster/20261225/field/3/telemetry`、`cluster/20261225/field/0/fleet`。
- 建议订阅：`cluster/<show_id>/<env>/+/+`（一个场次全部数据）。
- 地面站异常退出时，broker 会通过 LWT 在 `cluster/{show_id}/{env}/0/health` 发布 `{"online": false}` 遗言。

## 4. telemetry payload（单机遥测，QoS0）

```json
{
  "ts": 1765412987123,
  "ts_src": "gcs_utc_ms",
  "show_id": 20261225,
  "scene_id": null,
  "slot": 3,
  "drone_id": 1003,
  "fw": "airshow-3.3.3",
  "script": {
    "rev": null, "crc32": null,
    "progress_pct": 42, "reached": [0, 1, 2], "phase": "SHOW"
  },
  "state": { "fsm": "SHOW", "armed": true, "mode": "AUTO/MISSION" },
  "pose": {
    "x_mm": 12000, "y_mm": -3500, "z_mm": 80000,
    "roll_cdeg": 15, "pitch_cdeg": -8, "yaw_cdeg": 9000,
    "vx_cms": 120, "vy_cms": 0, "vz_cms": -30,
    "airspeed_cms": 1250, "groundspeed_cms": 1210, "climb_cms": -30
  },
  "gnss":   { "fix": 3, "sats": 14, "eph_cm": 120, "epv_cm": 180, "age_ms": null, "base_id": null },
  "power":  { "bat_mv": 16200, "bat_pct": 87, "curr_ma": -1500 },
  "link":   { "rssi_pct": 71, "rssi_raw": 180, "rtt_ms": null, "loss_pct": null },
  "health": { "cpu_pct": 25.0, "selftest_ok": true, "fail_mask": 0, "temp_c": null }
}
```

### 单位与口径约定

| 字段组 | 单位 | 说明 |
|---|---|---|
| `ts` | UTC epoch 毫秒 | **地面站接收时刻**的墙钟时间（`ts_src = "gcs_utc_ms"`）。注意：机载剧本执行另用 GNSS-UTC 绝对时间（T0），两者用途不同，请勿混用 |
| `pose.x/y/z_mm` | 毫米 | 本地 NED；z 为相对起飞面高度 |
| `pose.roll/pitch/yaw_cdeg` | 厘度（0.01°） | yaw 以北偏东计 |
| `pose.vx/vy/vz_cms`、`airspeed/groundspeed/climb_cms` | 厘米/秒 | |
| `gnss.fix` | — | 0 无 / 2 二维 / 3 三维定位（0–6 按 MAVLink 口径） |
| `gnss.eph_cm / epv_cm` | 厘米 | 水平/垂直定位精度 |
| `power.bat_mv` | 毫伏 | |
| `power.curr_ma` | 毫安 | 负值 = 放电 |
| `power.bat_pct` | 0–100 | |
| `link.rssi_pct` | 0–100 | 由原始 0–254 标度换算；`rssi_raw` 保留原值 |
| `health.cpu_pct` | 0–100 | 飞控 CPU 负载 |
| `health.selftest_ok` | bool | 传感器自检（`fail_mask == 0`） |
| `script.progress_pct` | 0–100 | 剧本执行进度 |
| `script.reached` | 数组 | 已到达航点 seq 列表 |

> **null 规则**：某字段组没有真实数据源时整组为 `null`（如仿真模式无 GPS → `"gnss": null`），**不会**出现假 0。订阅方判空即可。
> **补发标记**：重连补发的帧多一个 `"replay": true` 字段，且 `gnss/power/link/health` 为 null（历史数据不含扩展列）。

## 5. event payload（单机事件，QoS1）

```json
{
  "ts": 1765412988456,
  "show_id": 20261225,
  "slot": 3,
  "event": "TAKEOFF",
  "data": { "from": "STANDBY" }
}
```

| event | 触发时机 | data 典型内容 |
|---|---|---|
| `TAKEOFF` | 起飞（进入起飞阶段） | `{"from": "前一 mode"}` |
| `LAND` | 降落 | `{"from": ...}` |
| `MODE_RTL` | 切入返航模式 | `{"from": ...}` |
| `SHOW_START` | 剧本开始执行 | `{"seq": 起始航点}` |
| `SHOW_PROGRESS` | 剧本进度每 +10% | `{"pct": 30}` |
| `STATUSTEXT_WARN` | 飞控告警级 statustext | `{"text": "..."}` |

事件不参与断线补发（避免重复控制语义），请以实时消费为准。

## 6. fleet payload（全队聚合，QoS1，1 Hz）

```json
{
  "ts": 1765412989500,
  "show_id": 20261225,
  "fleet": {
    "total": 6, "online": 6, "armed": 6, "showing": 6,
    "min_sep_mm": 2000, "max_pos_err_mm": null, "avg_bat_pct": 84
  },
  "alerts": { "L1": 0, "L2": 0, "L3": 0, "L4": 0 }
}
```

| 字段 | 说明 |
|---|---|
| `fleet.total / online / armed / showing` | 编队总数 / 在线 / 已解锁 / 正在执行剧本 |
| `fleet.min_sep_mm` | 在线机两两**水平最小间距**（毫米） |
| `fleet.avg_bat_pct` | 有电量真值机器的平均电量（0–100；无真值 = null） |
| `alerts.L1` | 离线机数量 |
| `alerts.L2` | 低电量（<20%）机数量 |
| `alerts.L3` | GPS 未定位机数量 |
| `alerts.L4` | 机间距过近（<1.5 m）机数量 |

`alerts` 任一级别 > 0 即建议关注；L4 直接对应空中安全风险。

## 7. health payload（地面站心跳，QoS1，1 Hz，retain）

```json
{
  "ts": 1765412989600,
  "online": true,
  "ver": "3.3.3",
  "mqtt_broker": "ok",
  "published": 1717, "failed": 0, "dropped": 12, "connects": 1
}
```

| 字段 | 说明 |
|---|---|
| `online` | 地面站存活（异常退出时 broker 发 `{"online": false}` 遗言） |
| `ver` | 地面站软件版本 |
| `mqtt_broker` | 与 broker 的连接状态 `ok` / `down` |
| `published / failed` | 累计发布成功 / 失败帧数 |
| `dropped` | 内部发送队列满被丢弃的帧数（持续增长说明本地→broker 带宽不足） |
| `connects` | 累计成功 CONNACK 次数（>1 说明发生过断线重连） |

## 8. 订阅接入示例

### mosquitto_sub 快速验证

```bash
# 收一个场次全部数据
mosquitto_sub -h mqtt.example.com -p 1883 -t 'cluster/20261225/field/+/+' -v

# 只看 fleet 聚合与告警
mosquitto_sub -h mqtt.example.com -t 'cluster/20261225/field/0/fleet'
```

### Python（paho-mqtt）

```python
import json, paho.mqtt.client as mqtt

def on_message(c, u, msg):
    topic = msg.topic                      # cluster/{show}/{env}/{slot}/{kind}
    kind  = topic.split('/')[-1]
    payload = json.loads(msg.payload.decode('utf-8'))
    if kind == 'telemetry' and payload.get('replay'):
        return                             # 按需忽略补发帧
    print(topic, kind, payload.get('ts'), payload.get('slot'))

c = mqtt.Client(client_id='platform-01')
c.username_pw_set('observer', '****')
c.on_message = on_message
c.connect('mqtt.example.com', 1883, keepalive=30)
c.subscribe('cluster/20261225/field/+/+')
c.loop_forever()
```

### 零依赖监听工具 mqtt_listen.py（推荐）

交付包 `tools/` 内自带 `mqtt_listen.py`（纯标准库，无需安装任何第三方包），可直接连 broker 订阅并实时打印上报数据：

```bash
# 默认配置（读脚本同目录 mqtt.json，或内置默认 broker）订阅 cluster/#
python tools/mqtt_listen.py

# 指定 broker 与过滤条件，落盘 JSONL，30 秒后自动退出
python tools/mqtt_listen.py --host 81.69.248.210 --port 1883 \
  --user user002 --pass **** \
  --topic 'cluster/20261225/field/#' --out listen.jsonl --duration 30

# 打印完整 payload JSON（不做摘要）
python tools/mqtt_listen.py --full
```

输出示例：

```
[10:32:01] cluster/20260914/sim/0/health  ver=3.3.3 online=True broker=ok pub=17 fail=0 drop=0 conn=1
[10:32:01] cluster/20260914/sim/0/fleet  total=2 online=2 armed=2 showing=0 min_sep=None alerts={'L1': 0, ...}
[10:32:02] cluster/20260914/sim/3/telemetry  fsm=IDLE mode=MANUAL z=0.00m prog=None bat=None
```

- `--out` 落盘为 JSONL（每行一个 `{ts, topic, qos, payload}` 记录），可直接供下游程序离线分析
- 断线自动重连（指数退避），Ctrl-C 停止并打印分类统计
- 配置文件格式与地面站 `mqtt.json` 完全一致（host/port/user/pass）

## 9. 接入注意事项

1. **QoS0 会丢帧**：telemetry 为 QoS0（1 Hz 高频），网络抖动时允许少量丢失；对完整性要求高的统计请以远程查询端口（SQLite 落库）为准，MQTT 用于实时展示。
2. **broker 侧建议**：为地面站 client（`dbd-airshow`）配置足够的连接与发布权限；禁用不必要的 retained 清理。
3. **时钟口径**：所有 `ts` 均为地面站 UTC 墙钟毫秒。若平台侧需对齐演出时间轴，请以演出 T0 时刻标定偏移。
4. **多场次隔离**：同一 broker 承载多套系统时，用 `--mqtt-prefix`（如 `team_a/`）与不同 `--show-id` 区分。
5. **版本兼容**：payload 字段只增不改；未知字段请忽略，未知 event 类型请丢弃，保证向后兼容。
