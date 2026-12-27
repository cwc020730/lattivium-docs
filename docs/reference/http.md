# 本机调试接口

普通使用请用 [Bot 指令](./task-control)。开发调试可在配置中启用 `debugUiEnabled`，默认关闭。仅监听本机，默认端口 8787。返回 JSON，不提供网页面板。

```text
GET /api/state
GET /api/state?bot=Worker
POST /api/performance/start?phase=build
POST /api/performance/report?phase=build
POST /api/performance/stop?phase=build
POST /api/construction/survey
```

状态包含服务器刻数和 Bot 位置、维度、生命等信息。施工勘察需要请求体。停止任务请使用游戏内指令。
