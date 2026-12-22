# 集群表演无人机系统 · 数据基站外部接入指南

> 版本：3.3.4 ｜ 更新日期：2026-12-21 ｜ 适用服务：airshow-db 查询服务

---

## 1 服务说明

数据基站对外提供**只读**的航测数据查询服务。对接方（上位机、回放工具、第三方看板）通过 HTTP GET 拉取遥测采样、事件流与库统计。

本服务**不提供**任何飞行控制、剧本下发或机载指令能力 —— 查询面与控制面完全分离。

```
客户端 ──HTTP GET + Bearer Token──▶ 查询服务 :8152 ──只读──▶ 航测数据库
                                      │
                                      └─ GET /api/v1/version（唯一免鉴权，用于探活）
```

---

## 2 连接与鉴权

| 项 | 说明 |
|---|---|
| 服务地址 | `http://<部署机IP>:8152` |
| 监听端口 | `8152`（部署时可调整） |
| 协议 | HTTP/1.1，仅 GET；响应 `Content-Type: application/json; charset=utf-8` |
| 鉴权方式 | `Authorization: Bearer <token>`（除 `version` 外全部端点强制） |
| 探活端点 | `GET /api/v1/version`，免鉴权，返回服务版本 |
| 写操作 | 全部拒绝（带合法 token 的 POST/PUT/DELETE 同样返回 `403`） |

> **服务存活判定**：以 `/api/v1/version` 返回 `dbd_ver` 为准。不建议仅凭 TCP 连通性判断。

### 2.1 访问令牌

| Token | 角色 | 权限 |
|---|---|---|
| `<viewer-token>` | viewer | 只读：遥测 / 事件 / 统计 / 健康 |
| `<operator-token>` | operator | 只读（同上） |
| `<admin-token>` | admin | 只读（同上） |

- 三档令牌当前权限一致，均为只读；角色通过 `/api/v1/health` 的 `whoami` 字段回显，便于自检。
- `Bearer` 前缀大小写不敏感，**令牌本身大小写敏感**。
- 上表为占位符，实际令牌由部署方线下分发；生产环境请替换示例令牌并配合网络访问控制。

---

## 3 统一响应格式

所有端点（含错误响应）使用同一结构：

```json
{
  "code": 0,
  "msg": "ok",
  "trace_id": "04626dcc",
  "data": { }
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `code` | int | `0` 表示成功，非 0 见错误码表 |
| `msg` | string | 结果描述 |
| `trace_id` | string | 请求追踪号，报障时请提供 |
| `data` | object / null | 成功时的业务数据；错误时恒为 `null` |

> **成功判定需两层**：HTTP 状态码 `200` **且** 响应体 `code == 0`。只判断其一均不可靠。

### 3.1 错误码

| HTTP | code | 含义 | 处置建议 |
|---:|---:|---|---|
| 401 | 1006 | 令牌缺失或无效 | 检查 `Authorization` 请求头 |
| 403 | 1007 | 写方法被拒绝 | 本服务只读，请改用 GET |
| 404 | 1002 | 路径不存在 | 核对端点路径 |
| 500 | 4001 | 后端查询失败 | 携带 `trace_id` 联系运维 |
| 200 | 0 | 成功 | — |

---

## 4 接口清单

### 4.1 `GET /api/v1/version` — 探活（免鉴权）

```bash
curl --noproxy '*' http://127.0.0.1:8152/api/v1/version
```

```json
{
  "code": 0,
  "msg": "ok",
  "trace_id": "0136eed4",
  "data": {
    "dbd_ver": "3.3.3",
    "api_ver": "v1",
    "service": "airshow-db",
    "features": { "sqlite": true, "mqtt": true, "query": true }
  }
}
```

`features` 表示服务已启用的能力：数据落库、消息上报、远程查询。

### 4.2 `GET /api/v1/health` — 健康检查

```bash
curl --noproxy '*' -H "Authorization: Bearer <token>" \
  http://127.0.0.1:8152/api/v1/health
```

| 字段 | 说明 |
|---|---|
| `whoami` | 当前令牌角色（viewer / operator / admin） |
| `db` | 数据库统计，结构同 `/api/v1/stats` |
| `mqtt` | 消息上报客户端状态（未配置上报目标时为 disabled） |

### 4.3 `GET /api/v1/stats` — 库统计

```bash
curl --noproxy '*' -H "Authorization: Bearer <token>" \
  http://127.0.0.1:8152/api/v1/stats
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `telemetry_rows` | int | 遥测表当前行数 |
| `event_rows` | int | 事件表当前行数 |
| `first_ts_utc_ms` | int / null | 最早遥测的 UTC 毫秒时间戳（空库为 `null`） |
| `last_ts_utc_ms` | int / null | 最晚遥测的 UTC 毫秒时间戳（空库为 `null`） |
| `dropped` | int | 写队列满被丢弃的采样数；非 0 表示落库存在丢点 |
| `db_path` | string | 服务端数据库路径（排障用） |

### 4.4 `GET /api/v1/telemetry` — 航测遥测采样

公共查询参数（列表端点通用）：

| 参数 | 类型 | 默认 | 说明 |
|---|---|---:|---|
| `show_id` | int | 不过滤 | 场次号 |
| `env` | string | 不过滤 | 环境：`sim` / `rehearsal` / `live` |
| `slot` | int | 不过滤 | 机位号（= 机载 IP 末段 − 100） |
| `from_ms` | int | 不过滤 | 起始 UTC 毫秒（含） |
| `to_ms` | int | 不过滤 | 结束 UTC 毫秒（含） |
| `limit` | int | 1000 | 返回条数上限，最大 100000 |

```bash
curl --noproxy '*' -H "Authorization: Bearer <token>" \
  "http://127.0.0.1:8152/api/v1/telemetry?slot=1&limit=10"
```

返回示例：

```json
{
  "code": 0,
  "msg": "ok",
  "trace_id": "a1b2c3d4",
  "data": {
    "items": [
      {
        "id": 1,
        "ts": 1765420800000,
        "show_id": 20260914,
        "env": "sim",
        "slot": 1,
        "drone_id": 1,
        "x_mm": 1200,
        "y_mm": -800,
        "z_mm": 12500,
        "yaw_cdeg": 9100,
        "roll_cdeg": 0,
        "pitch_cdeg": 0,
        "vx_cms": 15,
        "vy_cms": -3,
        "vz_cms": 0,
        "lat_deg": 22.5,
        "lon_deg": 113.9,
        "alt_m": 12.5,
        "fsm": "MISSION",
        "armed": true,
        "mode": "AUTO.MISSION",
        "sim_rate": 1.0
      }
    ],
    "total": 1
  }
}
```

> `total` 为本次返回的 `items` 条数，**不是**库中总行数；库中总行数请查 `/api/v1/stats`。

### 4.5 `GET /api/v1/events` — 事件流

参数同 `/api/v1/telemetry`（`limit` 默认 500），额外支持：

| 参数 | 说明 |
|---|---|
| `kind` | 事件类型过滤，当前取值：`ARMED`、`DISARMED`、`MODE_RTL` |

```bash
curl --noproxy '*' -H "Authorization: Bearer <token>" \
  "http://127.0.0.1:8152/api/v1/events?kind=ARMED&limit=20"
```

`data.items[]` 字段：`id`、`ts`（UTC ms）、`show_id`、`env`、`slot`、`kind`、`payload`（JSON 对象，内容随事件类型变化）。

---

## 5 数据字段与单位口径

**单位换算是接入时最常见的错误来源**，请严格按下列口径处理。

| 数据类别 | 字段 | 单位 | 换算方式 |
|---|---|---|---|
| 时间戳 | `ts` | UTC epoch 毫秒 | 标准 Unix 毫秒时间戳，与 GNSS 周秒无关 |
| 相对位置 | `x_mm` / `y_mm` / `z_mm` | 毫米 | 米 = 毫米 ÷ 1000；`z` 相对起飞面 |
| 姿态角 | `yaw_cdeg` / `roll_cdeg` / `pitch_cdeg` | 厘度 | 度 = 厘度 ÷ 100 |
| 速度 | `vx_cms` / `vy_cms` / `vz_cms` | 厘米/秒 | 米/秒 = 厘米/秒 ÷ 100 |
| 地理坐标 | `lat_deg` / `lon_deg` | 度（浮点数真值） | 直接使用 |
| 海拔 | `alt_m` | 米（浮点数） | 直接使用 |
| 状态 | `fsm` / `mode` / `armed` | 字符串 / 布尔 | 直接使用 |
| 标识 | `show_id` / `slot` / `drone_id` | 整数 | 直接使用 |
| 仿真倍率 | `sim_rate` | 浮点数 | 直接使用 |

---

## 6 推荐接入流程

1. **探活**：`GET /api/v1/version`，确认 `dbd_ver=3.3.3`。
2. **连通性自检**：运行随附的 `db_api_selftest.py`，确认网络与鉴权配置正确。
3. **数据摸底**：`GET /api/v1/stats` 查看时间跨度、行数与 `dropped` 计数。
4. **拉取遥测**：按 `show_id` / `env` / `slot` 与 `from_ms` / `to_ms` 组合条件分批拉取 `/telemetry`。
5. **对齐事件**：需要起飞 / 降落 / RTL 时刻时拉取 `/events?kind=...`，用 `ts` 与遥测数据在同一 UTC 毫秒轴上对齐。

### 6.1 Python 接入示例（零依赖）

```python
import json
import urllib.request

BASE = "http://127.0.0.1:8152"
TOKEN = "<部署方分发的令牌>"

# 若所在网络存在代理且代理无法访问该内网地址，需绕过代理：
opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))


def get(path):
    req = urllib.request.Request(BASE + "/api/v1" + path)
    req.add_header("Authorization", "Bearer " + TOKEN)
    with opener.open(req, timeout=10) as r:
        env = json.loads(r.read().decode("utf-8"))
    if env["code"] != 0:                  # 两层判定：HTTP 200 不代表业务成功
        raise RuntimeError(env["msg"])
    return env["data"]


data = get("/telemetry?slot=1&limit=10")
for row in data["items"]:
    print(
        row["ts"],
        row["x_mm"] / 1000.0,
        row["y_mm"] / 1000.0,
        row["z_mm"] / 1000.0,
    )
```

---

## 7 安全说明

- 查询服务仅提供历史航测数据读取；即使被未授权访问，也无法获得飞行控制或剧本下发能力。
- 控制面（仅本机可访问）与查询面（可跨网段访问）相互分离，对空数据链路运行于独立进程。
- 一切写方法（POST / PUT / DELETE / PATCH）均返回 `403 / 1007`。
- 令牌为静态值，跨网段部署时请由部署方替换，并配合白名单 / 防火墙等网络访问控制。
- 查询端口可整体关闭，仅保留本机工作台功能。

---

## 8 接入注意事项

| 场景 | 说明 |
|---|---|
| 空库 | `/stats` 的时间字段为 `null`，列表端点返回 `items: []`、`total: 0` |
| 结果排序 | 遥测与事件按时间**升序**返回；如需最新数据，请结合 `from_ms` 缩小时间窗后取末条，或使用分页方式逐批拉取 |
| 并发能力 | 查询服务按连接串行处理，适合低频拉取；高并发场景请在上游做缓存或聚合 |
| 令牌角色 | 三档令牌权限一致，均为只读，请勿依赖角色区分读写能力 |

---

## 9 附：接口自检脚本

随附 `db_api_selftest.py`（单文件、无第三方依赖），可用于验证部署实例的连通性、鉴权、响应格式与接口字段。

```bash
python db_api_selftest.py --base http://127.0.0.1:8152
python db_api_selftest.py --base http://192.168.1.10:8152 --json > report.json
python db_api_selftest.py --base http://127.0.0.1:8152 --viewer-token <部署方分发的令牌>
```

退出码：`0` 全部通过 / `1` 存在失败项 / `2` 无法连接目标。完整参数见脚本 `--help`。
