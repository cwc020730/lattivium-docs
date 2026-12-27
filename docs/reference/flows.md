---
pageClass: execution-reference
outline: 2
---

# Flow

各入口接受下列 JSON 参数。默认值与约束由运行时契约生成。

## AccessContainerFlow

接近并打开容器。

### 指令

```text
/lattivium Worker enqueue AccessContainerFlow {"target":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `target` | `object` | `必填` |  |
| `target.x` | `integer` | `必填` |  |
| `target.y` | `integer` | `必填` |  |
| `target.z` | `integer` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue AccessContainerFlow <x> <y> <z>
```

## AcquireContainerItemsFlow

从指定容器取得所需物品。

### 指令

```text
/lattivium Worker enqueue AcquireContainerItemsFlow {"count":64,"item":"minecraft:stone","source":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `count` | `integer` | `必填` | minimum: 1 |
| `item` | `string` | `必填` |  |
| `source` | `object` | `必填` |  |
| `source.x` | `integer` | `必填` |  |
| `source.y` | `integer` | `必填` |  |
| `source.z` | `integer` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue AcquireContainerItemsFlow <x> <y> <z> <item> <count>
```

## AcquireMaterialsFlow

通过通用 Atlas 规划、生产和库存流程取得需求物品并随身携带；可声明取货后的实际返回位置，不进行交付或施工。

### 指令

```text
/lattivium Worker enqueue AcquireMaterialsFlow {"demand":[{"count":64,"item":"minecraft:sand"}]}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `demand` | `array` | `必填` | minItems: 1; maxItems: 128 |
| `demand[].count` | `integer` | `必填` | minimum: 1 |
| `demand[].item` | `string` | `必填` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `returnTo` | `optional` | `null` |  |

## ApproachAreaFlow

在当前维度内通过飞行或地面移动接近目标区域。

### 指令

```text
/lattivium Worker enqueue ApproachAreaFlow {"target":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `arriveDistance` | `number` | `0.6` | minimum: 1e-06 |
| `cruiseHeight` | `integer` | `325` | minimum: 321 |
| `settlingTicks` | `integer` | `240` | minimum: 1 |
| `target` | `object` | `必填` |  |
| `target.x` | `number` | `必填` |  |
| `target.y` | `number` | `必填` |  |
| `target.z` | `number` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue ApproachAreaFlow <x> <y> <z> [arriveDistance settlingTicks cruiseHeight]
```

## AtlasProductionPreviewTask

预览材料生产计划。

### 指令

```text
/lattivium Worker enqueue AtlasProductionPreviewTask {"deliveries":[{"dimension":"minecraft:overworld","position":{"x":0,"y":64,"z":0}}],"file":"example.litematic"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `deliveries` | `array` | `必填` | 各交付容器位置互不重复; minItems: 1; maxItems: 32 |
| `deliveries[].dimension` | `string` | `必填` |  |
| `deliveries[].position` | `object` | `必填` |  |
| `deliveries[].position.x` | `integer` | `必填` |  |
| `deliveries[].position.y` | `integer` | `必填` |  |
| `deliveries[].position.z` | `integer` | `必填` |  |
| `file` | `string` | `必填` | 支持：.litematic, .materials.json; 服务端世界目录下的 `schematics/`; 填写直属文件名 |

### 位置参数写法

```text
/lattivium <Bot> enqueue AtlasProductionPreviewTask <file.litematic|file.materials.json> <deliveryDimension> <x> <y> <z>
```

## AtlasSupplyTask

根据 Atlas 库存规划、取货、合成并交付材料。

### 指令

```text
/lattivium Worker enqueue AtlasSupplyTask {"deliveries":[{"dimension":"minecraft:overworld","position":{"x":0,"y":64,"z":0}}],"file":"example.litematic"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `deliveries` | `array` | `必填` | 各交付容器位置互不重复; minItems: 1; maxItems: 32 |
| `deliveries[].dimension` | `string` | `必填` |  |
| `deliveries[].position` | `object` | `必填` |  |
| `deliveries[].position.x` | `integer` | `必填` |  |
| `deliveries[].position.y` | `integer` | `必填` |  |
| `deliveries[].position.z` | `integer` | `必填` |  |
| `file` | `string` | `必填` | 支持：.litematic, .materials.json, .segment.json; 服务端世界目录下的 `schematics/`; 填写直属文件名 |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `useLooseCargo` | `boolean` | `false` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue AtlasSupplyTask <file> <deliveryDimension> <x> <y> <z> [USE_LOOSE_CARGO] [DEBUG|SOURCE_PRESERVING_DEBUG] [DELIVER_TO <dimension> <x> <y> <z>]...
```

## BuildPerimeterSandWallFlow

围绕边长为 6、12、16 或 32 格的内方形挖沟并落沙封边，每柱最多 96 格高，完成后返回起始工作位。Bot 从有支撑的干燥工作位出发，携带沙、工具及水下生存物资。

### 指令

```text
/lattivium Worker enqueue BuildPerimeterSandWallFlow {"bottomY":37,"innerMin":{"x":0,"y":62,"z":0},"size":6,"startDeck":{"x":-2,"y":63,"z":-1},"topY":62}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `bottomY` | `integer` | `必填` |  |
| `innerMin` | `object` | `必填` |  |
| `innerMin.x` | `integer` | `必填` |  |
| `innerMin.y` | `integer` | `必填` |  |
| `innerMin.z` | `integer` | `必填` |  |
| `minimumOriginalSeabedBlocks` | `integer` | `10` | minimum: 0; maximum: 96 |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `resumeSandColumns` | `integer` | `0` | minimum: 0; maximum: 131 |
| `size` | `integer` | `必填` | minimum: 6; maximum: 32 |
| `stagingAreas` | `array` | `[]` | minItems: 0; maxItems: 16 |
| `stagingAreas[].x` | `integer` | `必填` |  |
| `stagingAreas[].y` | `integer` | `必填` |  |
| `stagingAreas[].z` | `integer` | `必填` |  |
| `startDeck` | `object` | `必填` |  |
| `startDeck.x` | `integer` | `必填` |  |
| `startDeck.y` | `integer` | `必填` |  |
| `startDeck.z` | `integer` | `必填` |  |
| `topY` | `integer` | `必填` |  |

## BuildSchematicFlow

在 Bot 当前维度的指定原点建造；清场、临时通道和浅水围挡需分别授权。

### 指令

```text
/lattivium Worker enqueue BuildSchematicFlow {"file":"example.litematic","origin":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `allowTemporaryAccess` | `boolean` | `false` |  |
| `allowTemporaryIsolation` | `boolean` | `false` |  |
| `file` | `string` | `必填` | 支持：.litematic; 服务端世界目录下的 `schematics/` |
| `finishAt` | `optional` | `null` |  |
| `maxActiveTicks` | `optional` | `null` |  |
| `origin` | `object` | `必填` |  |
| `origin.x` | `number` | `必填` |  |
| `origin.y` | `number` | `必填` |  |
| `origin.z` | `number` | `必填` |  |
| `portalIgnitionArea` | `optional` | `null` |  |
| `prepareSite` | `boolean` | `false` |  |
| `requireFullHealthAtFinish` | `boolean` | `false` |  |
| `startupDelivery` | `optional` | `null` |  |
| `temporaryAccessArea` | `optional` | `null` |  |
| `waterPlacement` | `optional` | `null` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue BuildSchematicFlow <file.litematic> <x> <y> <z>
```

## BuildSchematicTask

按原理图建造，支持在已确认的边界正常停服后续建。

### 指令

```text
/lattivium Worker enqueue BuildSchematicTask {"file":"example.litematic","origin":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `allowTemporaryAccess` | `boolean` | `false` |  |
| `allowTemporaryIsolation` | `boolean` | `false` |  |
| `file` | `string` | `必填` | 支持：.litematic; 服务端世界目录下的 `schematics/` |
| `finishAt` | `optional` | `null` |  |
| `maxActiveTicks` | `optional` | `null` |  |
| `origin` | `object` | `必填` |  |
| `origin.x` | `number` | `必填` |  |
| `origin.y` | `number` | `必填` |  |
| `origin.z` | `number` | `必填` |  |
| `portalIgnitionArea` | `optional` | `null` |  |
| `prepareSite` | `boolean` | `false` |  |
| `requireFullHealthAtFinish` | `boolean` | `false` |  |
| `startupDelivery` | `optional` | `null` |  |
| `temporaryAccessArea` | `optional` | `null` |  |
| `waterPlacement` | `optional` | `null` |  |

## ClearAndSettleWaterColumnFlow

清除声明的有水竖柱内障碍，返回有支撑的干平台 deck 后落沙封满，再到达 finalDeck（默认 deck）。通用导航负责返回路径；每柱最多96格高，Bot携带沙、工具和原版水下生存物资。

### 指令

```text
/lattivium Worker enqueue ClearAndSettleWaterColumnFlow {"bottom":{"x":3,"y":58,"z":3},"deck":{"x":3,"y":63,"z":2},"operationSurface":{"x":2,"y":62,"z":3},"top":{"x":3,"y":62,"z":3}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `bottom` | `object` | `必填` |  |
| `bottom.x` | `integer` | `必填` |  |
| `bottom.y` | `integer` | `必填` |  |
| `bottom.z` | `integer` | `必填` |  |
| `deck` | `object` | `必填` |  |
| `deck.x` | `integer` | `必填` |  |
| `deck.y` | `integer` | `必填` |  |
| `deck.z` | `integer` | `必填` |  |
| `finalDeck` | `optional` | `null` | 省略时使用 deck；可指定 deck 或已完成柱顶上方一格 |
| `operationSurface` | `object` | `必填` |  |
| `operationSurface.x` | `integer` | `必填` |  |
| `operationSurface.y` | `integer` | `必填` |  |
| `operationSurface.z` | `integer` | `必填` |  |
| `top` | `object` | `必填` |  |
| `top.x` | `integer` | `必填` |  |
| `top.y` | `integer` | `必填` |  |
| `top.z` | `integer` | `必填` |  |

## DelayTask

等待指定游戏刻数。

### 指令

```text
/lattivium Worker enqueue DelayTask {"ticks":20}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `ticks` | `integer` | `必填` | minimum: 1; maximum: 1200 |

### 位置参数写法

```text
/lattivium <Bot> enqueue DelayTask <durationTicks>
```

## ElytraFlightFlow

使用鞘翅飞向目标。

### 指令

```text
/lattivium Worker enqueue ElytraFlightFlow {"target":{"x":0,"y":150,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `target` | `object` | `必填` |  |
| `target.x` | `number` | `必填` |  |
| `target.y` | `number` | `必填` |  |
| `target.z` | `number` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue ElytraFlightFlow <x> <y> <z>
```

## EnsureInventoryReadyFlow

准备已拥有的直接使用批次，归位库存并释放工作槽；任务批次使用 L1，incoming 声明入库数量，packingHeadroomSlots 显式声明额外盒内空容量，默认 0。缺少运输盒时使用共用来源查询和取货流程。

### 指令

```text
/lattivium Worker enqueue EnsureInventoryReadyFlow {"demand":[{"count":64,"item":"minecraft:sand"}],"emptySlots":2,"taskSlots":true}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `demand` | `array` | `[]` | minItems: 0; maxItems: 128 |
| `demand[].count` | `integer` | `必填` | minimum: 1 |
| `demand[].item` | `string` | `必填` |  |
| `emptySlots` | `integer` | `2` | minimum: 0; maximum: 36 |
| `incoming` | `array` | `[]` | minItems: 0; maxItems: 128 |
| `incoming[].count` | `integer` | `必填` | minimum: 1 |
| `incoming[].item` | `string` | `必填` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `packingHeadroomSlots` | `integer` | `0` | minimum: 0; maximum: 972 |
| `taskSlots` | `boolean` | `false` |  |

## ExcavateAreaFlow

清空包含两端的区域并将掉落物存入区外仓储；可指定液体封堵点。

### 指令

```text
/lattivium Worker enqueue ExcavateAreaFlow {"depots":[{"x":8,"y":64,"z":0}],"max":{"x":4,"y":66,"z":4},"min":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `depots` | `array` | `必填` | minItems: 1; maxItems: 1024 |
| `depots[].x` | `integer` | `必填` |  |
| `depots[].y` | `integer` | `必填` |  |
| `depots[].z` | `integer` | `必填` |  |
| `max` | `object` | `必填` |  |
| `max.x` | `integer` | `必填` |  |
| `max.y` | `integer` | `必填` |  |
| `max.z` | `integer` | `必填` |  |
| `min` | `object` | `必填` |  |
| `min.x` | `integer` | `必填` |  |
| `min.y` | `integer` | `必填` |  |
| `min.z` | `integer` | `必填` |  |
| `sealDepots` | `array` | `[]` | minItems: 0; maxItems: 1024 |
| `sealDepots[].x` | `integer` | `必填` |  |
| `sealDepots[].y` | `integer` | `必填` |  |
| `sealDepots[].z` | `integer` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue ExcavateAreaFlow <taskUUID> | <minX minY minZ> <maxX maxY maxZ> <depot triples> [--seal <outside seal triples>]
```

## ExcavateLayeredAreaFlow

从上到下逐层清理已隔离场地，先填液体再挖掘，可声明底部隔离，并记录仓储与普通掉落物回执。已有潜影盒须已加载，可含普通物品，其原生内容由共享组件读取、复核并保留；新增仓储位置为空位。mode 复用通用补给执行模式；选择海绵网格时须给出 furnace 和 furnaceFeet。

### 指令

```text
/lattivium Worker enqueue ExcavateLayeredAreaFlow {"depots":[{"x":-6,"y":64,"z":7}],"egress":{"x":0,"y":47,"z":7},"max":{"x":15,"y":62,"z":15},"min":{"x":0,"y":47,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `additionalDepots` | `array` | `[]` | minItems: 0; maxItems: 32 |
| `additionalDepots[].x` | `integer` | `必填` |  |
| `additionalDepots[].y` | `integer` | `必填` |  |
| `additionalDepots[].z` | `integer` | `必填` |  |
| `autonomousSupplies` | `boolean` | `false` |  |
| `depots` | `array` | `[]` | minItems: 0; maxItems: 8 |
| `depots[].x` | `integer` | `必填` |  |
| `depots[].y` | `integer` | `必填` |  |
| `depots[].z` | `integer` | `必填` |  |
| `drainageMode` | `string` | `"SOLID_FILL"` | `SOLID_FILL`, `SPONGE_GRID_WHEN_AVAILABLE` |
| `egress` | `object` | `必填` |  |
| `egress.x` | `integer` | `必填` |  |
| `egress.y` | `integer` | `必填` |  |
| `egress.z` | `integer` | `必填` |  |
| `furnace` | `optional` | `null` |  |
| `furnaceFeet` | `optional` | `null` |  |
| `max` | `object` | `必填` |  |
| `max.x` | `integer` | `必填` |  |
| `max.y` | `integer` | `必填` |  |
| `max.z` | `integer` | `必填` |  |
| `min` | `object` | `必填` |  |
| `min.x` | `integer` | `必填` |  |
| `min.y` | `integer` | `必填` |  |
| `min.z` | `integer` | `必填` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `sealBottom` | `boolean` | `false` |  |

## ExcavateSiteTask

准备区外工作站与脚手架井，分层清空 16×16、深 5 格的施工区域。

### 指令

```text
/lattivium Worker enqueue ExcavateSiteTask {"surfaceOrigin":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `accessSide` | `string` | `"WEST"` | `NORTH`, `EAST`, `SOUTH`, `WEST` |
| `foundationDepth` | `integer` | `1` | minimum: 0; maximum: 1 |
| `headroom` | `integer` | `2` | minimum: 2; maximum: 6 |
| `material` | `string` | `"minecraft:white_concrete"` |  |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `surfaceOrigin` | `object` | `必填` |  |
| `surfaceOrigin.x` | `integer` | `必填` |  |
| `surfaceOrigin.y` | `integer` | `必填` |  |
| `surfaceOrigin.z` | `integer` | `必填` |  |

## FireworkReserveFlow

根据行程距离补充烟花储备。

### 指令

```text
/lattivium Worker enqueue FireworkReserveFlow {"horizontalDistance":1000}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `horizontalDistance` | `number` | `必填` | minimum: 0 |

### 位置参数写法

```text
/lattivium <Bot> enqueue FireworkReserveFlow <horizontalDistance>
```

## FireworkUseFlow

使用烟花推动飞行。

### 指令

```text
/lattivium Worker enqueue FireworkUseFlow {}
```

参数：`{}`。

### 位置参数写法

```text
/lattivium <Bot> enqueue FireworkUseFlow
```

## JumpAction

执行跳跃。

### 指令

```text
/lattivium Worker enqueue JumpAction {}
```

参数：`{}`。

### 位置参数写法

```text
/lattivium <Bot> enqueue JumpAction
```

## LocalNavigationFlow

在当前维度内执行局部寻路，到达目标脚位。

### 指令

```text
/lattivium Worker enqueue LocalNavigationFlow {"target":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `target` | `object` | `必填` |  |
| `target.x` | `number` | `必填` |  |
| `target.y` | `number` | `必填` |  |
| `target.z` | `number` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue LocalNavigationFlow <x> <y> <z>
```

## LookAction

看向指定位置。

### 指令

```text
/lattivium Worker enqueue LookAction {"target":{"x":0,"y":65,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `maxAttempts` | `integer` | `3` | minimum: 1 |
| `target` | `object` | `必填` |  |
| `target.x` | `number` | `必填` |  |
| `target.y` | `number` | `必填` |  |
| `target.z` | `number` | `必填` |  |
| `toleranceDegrees` | `number` | `1.5` | minimum: 0 |

### 位置参数写法

```text
/lattivium <Bot> enqueue LookAction <x> <y> <z> [toleranceDegrees maxAttempts]
```

## MineBlockFlow

按施工保护与掉落规则挖掘一个方块。

### 指令

```text
/lattivium Worker enqueue MineBlockFlow {"target":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `target` | `object` | `必填` |  |
| `target.x` | `number` | `必填` |  |
| `target.y` | `number` | `必填` |  |
| `target.z` | `number` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue MineBlockFlow <x> <y> <z>
```

## MouseAction

执行鼠标按键输入。

### 指令

```text
/lattivium Worker enqueue MouseAction {"button":"RIGHT","mode":"ONCE"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `button` | `string` | `必填` | `LEFT`, `RIGHT` |
| `mode` | `string` | `必填` | `ONCE`, `CONTINUOUS` |

### 位置参数写法

```text
/lattivium <Bot> enqueue MouseAction <LEFT|RIGHT> <ONCE|CONTINUOUS>
```

## MoveAction

按指定方向、强度和时长移动。

### 指令

```text
/lattivium Worker enqueue MoveAction {"direction":"FORWARD","ticks":20}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `direction` | `string` | `必填` | `FORWARD`, `BACKWARD`, `LEFT`, `RIGHT` |
| `sprint` | `boolean` | `false` |  |
| `strength` | `number` | `1` | minimum: 0; maximum: 1 |
| `ticks` | `integer` | `必填` | minimum: 1; maximum: 2.14748e+09 |

### 位置参数写法

```text
/lattivium <Bot> enqueue MoveAction <FORWARD|BACKWARD|LEFT|RIGHT> <ticks> [strength [sprint]]
```

## OpenContainerFlow

打开触及范围内的容器。

### 指令

```text
/lattivium Worker enqueue OpenContainerFlow {"target":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `target` | `object` | `必填` |  |
| `target.x` | `integer` | `必填` |  |
| `target.y` | `integer` | `必填` |  |
| `target.z` | `integer` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue OpenContainerFlow <x> <y> <z>
```

## PortalJourneyFlow

穿越指定传送路线并离开出口触发区；target 用于路线选择。

### 指令

```text
/lattivium Worker enqueue PortalJourneyFlow {"destinationDimension":"minecraft:the_nether","entrance":{"x":0,"y":64,"z":0},"exit":{"x":0,"y":129,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `destinationDimension` | `string` | `必填` |  |
| `entrance` | `object` | `必填` |  |
| `entrance.x` | `integer` | `必填` |  |
| `entrance.y` | `integer` | `必填` |  |
| `entrance.z` | `integer` | `必填` |  |
| `exit` | `object` | `必填` |  |
| `exit.x` | `integer` | `必填` |  |
| `exit.y` | `integer` | `必填` |  |
| `exit.z` | `integer` | `必填` |  |
| `target` | `optional` | `null` | 路线选择参考点；完成条件为离开传送出口触发区 |

### 位置参数写法

```text
/lattivium <Bot> enqueue PortalJourneyFlow <destinationDimension> <entranceX> <entranceY> <entranceZ> <exitX> <exitY> <exitZ> [targetX targetY targetZ]
```

## PrepareAndExcavatePerimeterFlow

建造四面沙墙、干燥脚手架井、道路及工作站，逐层填液体并向下挖掘，完成后返回工作站。sealBottom 授权底部下一格的永久封底；autonomousSupplies 使用通用取货流程维持每层建材，并按需获取额外产物空盒。

### 指令

```text
/lattivium Worker enqueue PrepareAndExcavatePerimeterFlow {"bottomY":47,"innerMin":{"x":0,"y":62,"z":0},"size":16,"topY":62}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `autonomousSupplies` | `boolean` | `false` |  |
| `bottomY` | `integer` | `必填` |  |
| `drainageMode` | `optional` | `null` |  |
| `headroom` | `integer` | `3` | minimum: 2; maximum: 6 |
| `innerMin` | `object` | `必填` |  |
| `innerMin.x` | `integer` | `必填` |  |
| `innerMin.y` | `integer` | `必填` |  |
| `innerMin.z` | `integer` | `必填` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `reuseSandWall` | `boolean` | `false` |  |
| `sealBottom` | `boolean` | `false` |  |
| `size` | `integer` | `必填` | minimum: 6; maximum: 32 |
| `stagingAreas` | `array` | `[]` | minItems: 0; maxItems: 16 |
| `stagingAreas[].x` | `integer` | `必填` |  |
| `stagingAreas[].y` | `integer` | `必填` |  |
| `stagingAreas[].z` | `integer` | `必填` |  |
| `topY` | `integer` | `必填` |  |

## PreparePerimeterInfrastructureFlow

建造边长为 6、12、16 或 32 格的沙墙，隔水并将西侧一根沙柱改为脚手架井，再建造永久混凝土道路和区外工作站。每柱最多 96 格高，Bot 携带施工物资。内部清场使用独立入口。

### 指令

```text
/lattivium Worker enqueue PreparePerimeterInfrastructureFlow {"bottomY":47,"innerMin":{"x":0,"y":62,"z":0},"size":16,"topY":62}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `bottomY` | `integer` | `必填` |  |
| `headroom` | `integer` | `3` | minimum: 2; maximum: 6 |
| `innerMin` | `object` | `必填` |  |
| `innerMin.x` | `integer` | `必填` |  |
| `innerMin.y` | `integer` | `必填` |  |
| `innerMin.z` | `integer` | `必填` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `reuseSandWall` | `boolean` | `false` |  |
| `size` | `integer` | `必填` | minimum: 6; maximum: 32 |
| `stagingAreas` | `array` | `[]` | minItems: 0; maxItems: 16 |
| `stagingAreas[].x` | `integer` | `必填` |  |
| `stagingAreas[].y` | `integer` | `必填` |  |
| `stagingAreas[].z` | `integer` | `必填` |  |
| `topY` | `integer` | `必填` |  |

## PreparePlatformTask

清理平台上方空间并铺设地板；可授权一层地基。

### 指令

```text
/lattivium Worker enqueue PreparePlatformTask {"max":{"x":4,"y":66,"z":6},"min":{"x":0,"y":63,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `foundationDepth` | `integer` | `0` | minimum: 0; maximum: 1 |
| `material` | `string` | `"minecraft:white_concrete"` |  |
| `max` | `object` | `必填` |  |
| `max.x` | `integer` | `必填` |  |
| `max.y` | `integer` | `必填` |  |
| `max.z` | `integer` | `必填` |  |
| `min` | `object` | `必填` |  |
| `min.x` | `integer` | `必填` |  |
| `min.y` | `integer` | `必填` |  |
| `min.z` | `integer` | `必填` |  |

## PrepareSiteInfrastructureTask

在显式允许的区块内勘察并建造干燥贴边脚手架井、道路和工作站，验证井底往返。

### 指令

```text
/lattivium Worker enqueue PrepareSiteInfrastructureTask {"admittedChunks":[{"x":-1,"z":-1},{"x":-1,"z":0},{"x":-1,"z":1},{"x":0,"z":-1},{"x":0,"z":0},{"x":0,"z":1},{"x":1,"z":-1},{"x":1,"z":0},{"x":1,"z":1}],"surfaceOrigin":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `admittedChunks` | `array` | `必填` | minItems: 1; maxItems: 81 |
| `admittedChunks[].x` | `integer` | `必填` | minimum: -1.875e+06; maximum: 1.875e+06 |
| `admittedChunks[].z` | `integer` | `必填` | minimum: -1.875e+06; maximum: 1.875e+06 |
| `emptyBoxes` | `integer` | `0` | minimum: 0; maximum: 16 |
| `fillStock` | `integer` | `0` | minimum: 0; maximum: 1728 |
| `headroom` | `integer` | `4` | minimum: 2; maximum: 6 |
| `material` | `string` | `"minecraft:white_concrete"` |  |
| `outputBoxes` | `integer` | `4` | minimum: 2; maximum: 8 |
| `sandStock` | `integer` | `0` | minimum: 0; maximum: 1728 |
| `scaffoldStock` | `integer` | `0` | minimum: 0; maximum: 1728 |
| `surfaceOrigin` | `object` | `必填` |  |
| `surfaceOrigin.x` | `integer` | `必填` |  |
| `surfaceOrigin.y` | `integer` | `必填` |  |
| `surfaceOrigin.z` | `integer` | `必填` |  |

## PrepareWorkstationFlow

在施工区外搭建工作站并配置容器。

### 指令

```text
/lattivium Worker enqueue PrepareWorkstationFlow {"excavationMax":{"x":4,"y":64,"z":4},"excavationMin":{"x":0,"y":60,"z":0},"origin":{"x":8,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `emptyBoxes` | `integer` | `4` | minimum: 0; maximum: 16 |
| `excavationMax` | `object` | `必填` |  |
| `excavationMax.x` | `integer` | `必填` |  |
| `excavationMax.y` | `integer` | `必填` |  |
| `excavationMax.z` | `integer` | `必填` |  |
| `excavationMin` | `object` | `必填` |  |
| `excavationMin.x` | `integer` | `必填` |  |
| `excavationMin.y` | `integer` | `必填` |  |
| `excavationMin.z` | `integer` | `必填` |  |
| `fillBlocks` | `integer` | `16` | minimum: 0; maximum: 1728 |
| `floor` | `string` | `""` |  |
| `foundationDepth` | `integer` | `0` | minimum: 0; maximum: 1 |
| `headroom` | `integer` | `4` | minimum: 2; maximum: 6 |
| `origin` | `object` | `必填` |  |
| `origin.x` | `integer` | `必填` |  |
| `origin.y` | `integer` | `必填` |  |
| `origin.z` | `integer` | `必填` |  |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `sand` | `integer` | `16` | minimum: 0; maximum: 1728 |
| `scaffolding` | `integer` | `16` | minimum: 0; maximum: 1728 |

## ResumeExcavateSiteTask

接续工地清场检查点，或复核已完成的工地。

### 指令

```text
/lattivium Worker enqueue ResumeExcavateSiteTask {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `taskId` | `string` | `必填` |  |

## ResumeExcavation

从世界中保存的检查点恢复清场任务。

### 指令

```text
/lattivium Worker enqueue ResumeExcavation {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `taskId` | `string` | `必填` | 清场检查点 UUID |

## ResumeLayeredExcavation

从活动区域检查点接续已取消的独立分层开挖，先核对未结补给、表层清理和底部隔离。

### 指令

```text
/lattivium Worker enqueue ResumeLayeredExcavation {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `taskId` | `string` | `必填` |  |

## ResumePerimeterExcavation

接续开挖阶段取消的围挡总任务，保留设施、取料与生产记录；有未结义务时拒绝恢复。

### 指令

```text
/lattivium Worker enqueue ResumePerimeterExcavation {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `taskId` | `string` | `必填` |  |

## SelectHotbarAction

选择快捷栏槽位。

### 指令

```text
/lattivium Worker enqueue SelectHotbarAction {"slot":0}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `slot` | `integer` | `必填` | minimum: 0; maximum: 8 |

### 位置参数写法

```text
/lattivium <Bot> enqueue SelectHotbarAction <zeroBasedSlot>
```

## TransferItemsFlow

按方向和数量转移指定物品。

### 指令

```text
/lattivium Worker enqueue TransferItemsFlow {"count":64,"direction":"WITHDRAW","item":"minecraft:stone"}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `count` | `integer` | `必填` | minimum: 1 |
| `direction` | `string` | `必填` | `DEPOSIT`, `WITHDRAW` |
| `item` | `string` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue TransferItemsFlow <DEPOSIT|WITHDRAW> <item> <count>
```

## TravelToFlow

使用 Atlas 传送门路线与局部导航，到达指定维度的目标脚位。

### 指令

```text
/lattivium Worker enqueue TravelToFlow {"dimension":"minecraft:overworld","target":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `dimension` | `string` | `必填` | 服务端已加载的维度标识符 |
| `target` | `object` | `必填` | Bot 脚位；到达方块底面中心 0.75 格范围内 |
| `target.x` | `integer` | `必填` |  |
| `target.y` | `integer` | `必填` |  |
| `target.z` | `integer` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue TravelToFlow <dimension> <x> <y> <z>
```

## UseFlow

对目标方块使用指定手。

### 指令

```text
/lattivium Worker enqueue UseFlow {"target":{"x":0,"y":64,"z":0}}
```

### 参数

| 字段 | 类型 | 默认值 | 约束 |
| --- | --- | --- | --- |
| `target` | `object` | `必填` |  |
| `target.x` | `integer` | `必填` |  |
| `target.y` | `integer` | `必填` |  |
| `target.z` | `integer` | `必填` |  |

### 位置参数写法

```text
/lattivium <Bot> enqueue UseFlow <x> <y> <z>
```
