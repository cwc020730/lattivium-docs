# Local debug API

Use [Bot commands](./task-control) for normal operation. For development, enable `debugUiEnabled` (off by default). The loopback API on port 8787 serves JSON, not a dashboard.

```text
GET /api/state
GET /api/state?bot=Worker
POST /api/performance/start?phase=build
POST /api/performance/report?phase=build
POST /api/performance/stop?phase=build
POST /api/construction/survey
```

State includes server tick, Bot position, dimension and vitals. A construction survey needs a request body. Use in-game commands for cancellation.
