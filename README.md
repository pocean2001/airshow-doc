# airshow-doc · 集群表演无人机地面站对外对接文档

> 基线：airshow-qemu-rs **v3.3.3**（2026-12-21 打包）
> 面向外部控制系统/数据平台的接入文档与 API 测试页面，随地面站版本升级同步更新。

## 文档清单

| 文档 | 版本对应 | 说明 |
|---|---|---|
| [v3.3-远程操控API-对外对接.md](docs/v3.3-远程操控API-对外对接.md) | v3.3.x | 远程操控 API（控制面 8153）：鉴权/文件下发/检查单/飞行指令/RTK/回调 Webhook（§6 已实现，HMAC-SHA256 签名，1s/5s/30s 重试） |
| [DB接口-外部接入指南-对外版.md](docs/DB接口-外部接入指南-对外版.md) | v3.0+ | 航测数据只读查询端口 8152：REST 查询接口、Token 鉴权、数据 schema |
| [MQTT上报-外部接入指南-对外版.md](docs/MQTT上报-外部接入指南-对外版.md) | v3.2+ | 航测数据 MQTT 上报：topic 规划 `cluster/{show_id}/{env}/{slot}/{kind}`、payload 示例、订阅接入 |
| [v3.3-升级需求.md](docs/v3.3-升级需求.md) | v3.3.x | v3.3 总体升级需求（背景/范围/接口规划） |

每份文档均有 `.md` 源与自包含 `.html`（离线可看，可直接打印）。

## API 测试页面

`web/api_test.html` —— 远程操控 API 测试台（对应 v3.3.1+ 版面）：

- 正式使用方式：地面站启动后访问 `http://<地面站IP>:8153/apitest`（由运行时直出，含禁缓存头）
- 本仓库页面为源码基线，可独立打开查看版面；请求功能需连真实后端
- 版面：左栏配置（连接/端点树/请求编辑），右栏状态（运行统计/远程控制状态/响应/请求日志），全栏目可折叠

## 对外端口一览

| 端口 | 用途 | 鉴权 |
|---|---|---|
| 8152 | 航测数据只读查询 | Bearer Token（viewer/operator/admin 三档） |
| 8153 | 远程操控控制面 + 测试台 `/apitest` | Bearer Token 三档 + 10 req/s 限流 |
| 1883 | MQTT 航测上报（broker 侧） | 用户名/密码 |

## 安全红线（重要）

- T0 起飞**必须显式** `POST /api/v1/control/start_show`，`run_mode=auto` 只允许 upload→verify→preflight 连续执行，无全自动起飞
- 回调推送带 `X-Show-Signature: sha256=HMAC-SHA256(secret, body)`，接收方必须验签
- 演出期禁发全量剧本；未列于白名单的 MAVLink 原生指令一律拒绝
