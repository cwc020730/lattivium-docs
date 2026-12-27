---
pageClass: execution-reference
outline: 2
---

# Flow

Each entry accepts the JSON object shown below. Defaults and constraints come from the runtime contract.

## AccessContainerFlow

Approach and open a container.

### Command

```text
/lattivium Worker enqueue AccessContainerFlow {"target":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `target` | `object` | `Required` |  |
| `target.x` | `integer` | `Required` |  |
| `target.y` | `integer` | `Required` |  |
| `target.z` | `integer` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue AccessContainerFlow <x> <y> <z>
```

## AcquireContainerItemsFlow

Acquire an exact count from a container in the current dimension.

### Command

```text
/lattivium Worker enqueue AcquireContainerItemsFlow {"count":64,"item":"minecraft:stone","source":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `count` | `integer` | `Required` | minimum: 1 |
| `item` | `string` | `Required` |  |
| `source` | `object` | `Required` |  |
| `source.x` | `integer` | `Required` |  |
| `source.y` | `integer` | `Required` |  |
| `source.z` | `integer` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue AcquireContainerItemsFlow <x> <y> <z> <item> <count>
```

## AcquireMaterialsFlow

Acquire a material demand into carried inventory through the shared Atlas, production and inventory workflows. Optional returnTo requires arrival after acquisition; no delivery or construction is performed.

### Command

```text
/lattivium Worker enqueue AcquireMaterialsFlow {"demand":[{"count":64,"item":"minecraft:sand"}]}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `demand` | `array` | `Required` | minItems: 1; maxItems: 128 |
| `demand[].count` | `integer` | `Required` | minimum: 1 |
| `demand[].item` | `string` | `Required` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `returnTo` | `optional` | `null` |  |

## ApproachAreaFlow

Travel toward an area using a flight policy.

### Command

```text
/lattivium Worker enqueue ApproachAreaFlow {"target":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `arriveDistance` | `number` | `0.6` | minimum: 1e-06 |
| `cruiseHeight` | `integer` | `325` | minimum: 321 |
| `settlingTicks` | `integer` | `240` | minimum: 1 |
| `target` | `object` | `Required` |  |
| `target.x` | `number` | `Required` |  |
| `target.y` | `number` | `Required` |  |
| `target.z` | `number` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue ApproachAreaFlow <x> <y> <z> [arriveDistance settlingTicks cruiseHeight]
```

## AtlasProductionPreviewTask

Preview material production without collecting or crafting items.

### Command

```text
/lattivium Worker enqueue AtlasProductionPreviewTask {"deliveries":[{"dimension":"minecraft:overworld","position":{"x":0,"y":64,"z":0}}],"file":"example.litematic"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `deliveries` | `array` | `Required` | Distinct container locations; minItems: 1; maxItems: 32 |
| `deliveries[].dimension` | `string` | `Required` |  |
| `deliveries[].position` | `object` | `Required` |  |
| `deliveries[].position.x` | `integer` | `Required` |  |
| `deliveries[].position.y` | `integer` | `Required` |  |
| `deliveries[].position.z` | `integer` | `Required` |  |
| `file` | `string` | `Required` | Accepted: .litematic, .materials.json; Path under the server world’s `schematics/`; Direct child filename |

### Positional syntax

```text
/lattivium <Bot> enqueue AtlasProductionPreviewTask <file.litematic|file.materials.json> <deliveryDimension> <x> <y> <z>
```

## AtlasSupplyTask

Plan, acquire, craft and deliver materials using Atlas stock observations.

### Command

```text
/lattivium Worker enqueue AtlasSupplyTask {"deliveries":[{"dimension":"minecraft:overworld","position":{"x":0,"y":64,"z":0}}],"file":"example.litematic"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `deliveries` | `array` | `Required` | Distinct container locations; minItems: 1; maxItems: 32 |
| `deliveries[].dimension` | `string` | `Required` |  |
| `deliveries[].position` | `object` | `Required` |  |
| `deliveries[].position.x` | `integer` | `Required` |  |
| `deliveries[].position.y` | `integer` | `Required` |  |
| `deliveries[].position.z` | `integer` | `Required` |  |
| `file` | `string` | `Required` | Accepted: .litematic, .materials.json, .segment.json; Path under the server world’s `schematics/`; Direct child filename |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `useLooseCargo` | `boolean` | `false` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue AtlasSupplyTask <file> <deliveryDimension> <x> <y> <z> [USE_LOOSE_CARGO] [DEBUG|SOURCE_PRESERVING_DEBUG] [DELIVER_TO <dimension> <x> <y> <z>]...
```

## BuildPerimeterSandWallFlow

Mine each water-wall column into the original seabed, settle real sand around a 6-, 12-, 16- or 32-block inner square, and return to the starting deck. Wall height is at most 96 blocks. The Bot begins on the supported dry startDeck with sand, tools and underwater survival supplies.

### Command

```text
/lattivium Worker enqueue BuildPerimeterSandWallFlow {"bottomY":37,"innerMin":{"x":0,"y":62,"z":0},"size":6,"startDeck":{"x":-2,"y":63,"z":-1},"topY":62}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `bottomY` | `integer` | `Required` |  |
| `innerMin` | `object` | `Required` |  |
| `innerMin.x` | `integer` | `Required` |  |
| `innerMin.y` | `integer` | `Required` |  |
| `innerMin.z` | `integer` | `Required` |  |
| `minimumOriginalSeabedBlocks` | `integer` | `10` | minimum: 0; maximum: 96 |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `resumeSandColumns` | `integer` | `0` | minimum: 0; maximum: 131 |
| `size` | `integer` | `Required` | minimum: 6; maximum: 32 |
| `stagingAreas` | `array` | `[]` | minItems: 0; maxItems: 16 |
| `stagingAreas[].x` | `integer` | `Required` |  |
| `stagingAreas[].y` | `integer` | `Required` |  |
| `stagingAreas[].z` | `integer` | `Required` |  |
| `startDeck` | `object` | `Required` |  |
| `startDeck.x` | `integer` | `Required` |  |
| `startDeck.y` | `integer` | `Required` |  |
| `startDeck.z` | `integer` | `Required` |  |
| `topY` | `integer` | `Required` |  |

## BuildSchematicFlow

Build a schematic at an origin in the current dimension. prepareSite explicitly authorizes bounded terrain clearance and platform preparation inside its box; omitted preparation preserves the original schematic-only authority. allowTemporaryIsolation separately authorizes a temporary one-cell side ring for shallow water; permanent floor handoff precedes its removal. allowTemporaryAccess separately authorizes recoverable temporary access supports planned from the building geometry, with material supplied for the selected plan, only in dry, non-building AIR cells; temporaryAccessArea explicitly selects their placement box, otherwise the original blueprint box applies. This never expands clearing or permanent targets. Optional maxActiveTicks is a total owned-active-tick allowance, preserved across task restart. By default, separately timed supply loading, material acquisition and travel to site do not consume the plan's construction allowance. portalIgnitionArea separately authorizes the original six-cell X-axis portal effect after frame construction and temporary cleanup, using one real flint-and-steel input; this new intent is not checkpointable. With prepareSite, optional world grant sites/operator/material-source.json permits exposed one-for-one harvest on shortage (BuildSchematicFlow only). Set layered=true in that grant to follow supported, non-falling blocks of the same type downward inside it, exposing each before mining. ordinaryDrops=true additionally permits mining stone or deepslate for its cobbled form.

### Command

```text
/lattivium Worker enqueue BuildSchematicFlow {"file":"example.litematic","origin":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `allowTemporaryAccess` | `boolean` | `false` |  |
| `allowTemporaryIsolation` | `boolean` | `false` |  |
| `file` | `string` | `Required` | Accepted: .litematic; Path under the server world’s `schematics/` |
| `finishAt` | `optional` | `null` |  |
| `maxActiveTicks` | `optional` | `null` |  |
| `origin` | `object` | `Required` |  |
| `origin.x` | `number` | `Required` |  |
| `origin.y` | `number` | `Required` |  |
| `origin.z` | `number` | `Required` |  |
| `portalIgnitionArea` | `optional` | `null` |  |
| `prepareSite` | `boolean` | `false` |  |
| `requireFullHealthAtFinish` | `boolean` | `false` |  |
| `startupDelivery` | `optional` | `null` |  |
| `temporaryAccessArea` | `optional` | `null` |  |
| `waterPlacement` | `optional` | `null` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue BuildSchematicFlow <file.litematic> <x> <y> <z>
```

## BuildSchematicTask

Build a schematic with persistent task identity and confirmed-boundary normal-stop continuation.

### Command

```text
/lattivium Worker enqueue BuildSchematicTask {"file":"example.litematic","origin":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `allowTemporaryAccess` | `boolean` | `false` |  |
| `allowTemporaryIsolation` | `boolean` | `false` |  |
| `file` | `string` | `Required` | Accepted: .litematic; Path under the server world’s `schematics/` |
| `finishAt` | `optional` | `null` |  |
| `maxActiveTicks` | `optional` | `null` |  |
| `origin` | `object` | `Required` |  |
| `origin.x` | `number` | `Required` |  |
| `origin.y` | `number` | `Required` |  |
| `origin.z` | `number` | `Required` |  |
| `portalIgnitionArea` | `optional` | `null` |  |
| `prepareSite` | `boolean` | `false` |  |
| `requireFullHealthAtFinish` | `boolean` | `false` |  |
| `startupDelivery` | `optional` | `null` |  |
| `temporaryAccessArea` | `optional` | `null` |  |
| `waterPlacement` | `optional` | `null` |  |

## ClearAndSettleWaterColumnFlow

Clear one declared flooded column, return to its supported dry deck, settle sand into every declared Y, then reach finalDeck (defaults to deck). Navigation owns the routes. Height is at most 96 blocks; the Bot carries sand, tools and native underwater survival supplies.

### Command

```text
/lattivium Worker enqueue ClearAndSettleWaterColumnFlow {"bottom":{"x":3,"y":58,"z":3},"deck":{"x":3,"y":63,"z":2},"operationSurface":{"x":2,"y":62,"z":3},"top":{"x":3,"y":62,"z":3}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `bottom` | `object` | `Required` |  |
| `bottom.x` | `integer` | `Required` |  |
| `bottom.y` | `integer` | `Required` |  |
| `bottom.z` | `integer` | `Required` |  |
| `deck` | `object` | `Required` |  |
| `deck.x` | `integer` | `Required` |  |
| `deck.y` | `integer` | `Required` |  |
| `deck.z` | `integer` | `Required` |  |
| `finalDeck` | `optional` | `null` | Defaults to deck; accepts deck or the completed column top plus one Y |
| `operationSurface` | `object` | `Required` |  |
| `operationSurface.x` | `integer` | `Required` |  |
| `operationSurface.y` | `integer` | `Required` |  |
| `operationSurface.z` | `integer` | `Required` |  |
| `top` | `object` | `Required` |  |
| `top.x` | `integer` | `Required` |  |
| `top.y` | `integer` | `Required` |  |
| `top.z` | `integer` | `Required` |  |

## DelayTask

Wait for a bounded number of game ticks.

### Command

```text
/lattivium Worker enqueue DelayTask {"ticks":20}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `ticks` | `integer` | `Required` | minimum: 1; maximum: 1200 |

### Positional syntax

```text
/lattivium <Bot> enqueue DelayTask <durationTicks>
```

## ElytraFlightFlow

Fly toward a position using carried equipment and rockets.

### Command

```text
/lattivium Worker enqueue ElytraFlightFlow {"target":{"x":0,"y":150,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `target` | `object` | `Required` |  |
| `target.x` | `number` | `Required` |  |
| `target.y` | `number` | `Required` |  |
| `target.z` | `number` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue ElytraFlightFlow <x> <y> <z>
```

## EnsureInventoryReadyFlow

Prepare an owned direct-use batch, restore inventory levels and free working slots. taskSlots keeps the batch in L1 alongside L0 reserves; incoming declares the next acquisition's capacity. packingHeadroomSlots explicitly reserves future packing capacity in owned transport boxes, default zero. Missing transport boxes use the shared Atlas source lookup and acquisition workflow.

### Command

```text
/lattivium Worker enqueue EnsureInventoryReadyFlow {"demand":[{"count":64,"item":"minecraft:sand"}],"emptySlots":2,"taskSlots":true}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `demand` | `array` | `[]` | minItems: 0; maxItems: 128 |
| `demand[].count` | `integer` | `Required` | minimum: 1 |
| `demand[].item` | `string` | `Required` |  |
| `emptySlots` | `integer` | `2` | minimum: 0; maximum: 36 |
| `incoming` | `array` | `[]` | minItems: 0; maxItems: 128 |
| `incoming[].count` | `integer` | `Required` | minimum: 1 |
| `incoming[].item` | `string` | `Required` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `packingHeadroomSlots` | `integer` | `0` | minimum: 0; maximum: 972 |
| `taskSlots` | `boolean` | `false` |  |

## ExcavateAreaFlow

Clear an inclusive area and store drops in outside depots; optional seal depots supply liquid containment blocks.

### Command

```text
/lattivium Worker enqueue ExcavateAreaFlow {"depots":[{"x":8,"y":64,"z":0}],"max":{"x":4,"y":66,"z":4},"min":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `depots` | `array` | `Required` | minItems: 1; maxItems: 1024 |
| `depots[].x` | `integer` | `Required` |  |
| `depots[].y` | `integer` | `Required` |  |
| `depots[].z` | `integer` | `Required` |  |
| `max` | `object` | `Required` |  |
| `max.x` | `integer` | `Required` |  |
| `max.y` | `integer` | `Required` |  |
| `max.z` | `integer` | `Required` |  |
| `min` | `object` | `Required` |  |
| `min.x` | `integer` | `Required` |  |
| `min.y` | `integer` | `Required` |  |
| `min.z` | `integer` | `Required` |  |
| `sealDepots` | `array` | `[]` | minItems: 0; maxItems: 1024 |
| `sealDepots[].x` | `integer` | `Required` |  |
| `sealDepots[].y` | `integer` | `Required` |  |
| `sealDepots[].z` | `integer` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue ExcavateAreaFlow <taskUUID> | <minX minY minZ> <maxX maxY maxZ> <depot triples> [--seal <outside seal triples>]
```

## ExcavateLayeredAreaFlow

Clear a prepared sealed volume from top to bottom. Replace liquids within each layer before mining it, and retain depot and abandoned-drop receipts across layers. The egress lies inside the bottom layer; depots are loaded existing shulker boxes outside the volume, whose native plain contents are snapshotted and preserved, while additionalDepots are supported free positions for carried or autonomously acquired empty boxes. At least one storage position is required. mode controls shared supply execution; sponge-grid drainage requires declared furnace and furnaceFeet positions.

### Command

```text
/lattivium Worker enqueue ExcavateLayeredAreaFlow {"depots":[{"x":-6,"y":64,"z":7}],"egress":{"x":0,"y":47,"z":7},"max":{"x":15,"y":62,"z":15},"min":{"x":0,"y":47,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `additionalDepots` | `array` | `[]` | minItems: 0; maxItems: 32 |
| `additionalDepots[].x` | `integer` | `Required` |  |
| `additionalDepots[].y` | `integer` | `Required` |  |
| `additionalDepots[].z` | `integer` | `Required` |  |
| `autonomousSupplies` | `boolean` | `false` |  |
| `depots` | `array` | `[]` | minItems: 0; maxItems: 8 |
| `depots[].x` | `integer` | `Required` |  |
| `depots[].y` | `integer` | `Required` |  |
| `depots[].z` | `integer` | `Required` |  |
| `drainageMode` | `string` | `"SOLID_FILL"` | `SOLID_FILL`, `SPONGE_GRID_WHEN_AVAILABLE` |
| `egress` | `object` | `Required` |  |
| `egress.x` | `integer` | `Required` |  |
| `egress.y` | `integer` | `Required` |  |
| `egress.z` | `integer` | `Required` |  |
| `furnace` | `optional` | `null` |  |
| `furnaceFeet` | `optional` | `null` |  |
| `max` | `object` | `Required` |  |
| `max.x` | `integer` | `Required` |  |
| `max.y` | `integer` | `Required` |  |
| `max.z` | `integer` | `Required` |  |
| `min` | `object` | `Required` |  |
| `min.x` | `integer` | `Required` |  |
| `min.y` | `integer` | `Required` |  |
| `min.z` | `integer` | `Required` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `sealBottom` | `boolean` | `false` |  |

## ExcavateSiteTask

Excavate a 16x16 site five blocks below surfaceOrigin.y, with an outside workstation and scaffold shaft. Survey water before work; raise the workstation deck one block when its floor meets water. foundationDepth authorizes support below that deck. Build and verify each layer entrance before clearing that layer.

### Command

```text
/lattivium Worker enqueue ExcavateSiteTask {"surfaceOrigin":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `accessSide` | `string` | `"WEST"` | `NORTH`, `EAST`, `SOUTH`, `WEST` |
| `foundationDepth` | `integer` | `1` | minimum: 0; maximum: 1 |
| `headroom` | `integer` | `2` | minimum: 2; maximum: 6 |
| `material` | `string` | `"minecraft:white_concrete"` |  |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `surfaceOrigin` | `object` | `Required` |  |
| `surfaceOrigin.x` | `integer` | `Required` |  |
| `surfaceOrigin.y` | `integer` | `Required` |  |
| `surfaceOrigin.z` | `integer` | `Required` |  |

## FireworkReserveFlow

Prepare carried rocket reserves for a horizontal distance, including carried shulker contents.

### Command

```text
/lattivium Worker enqueue FireworkReserveFlow {"horizontalDistance":1000}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `horizontalDistance` | `number` | `Required` | minimum: 0 |

### Positional syntax

```text
/lattivium <Bot> enqueue FireworkReserveFlow <horizontalDistance>
```

## FireworkUseFlow

Use one carried rocket.

### Command

```text
/lattivium Worker enqueue FireworkUseFlow {}
```

Parameters: `{}`.

### Positional syntax

```text
/lattivium <Bot> enqueue FireworkUseFlow
```

## JumpAction

Press jump once.

### Command

```text
/lattivium Worker enqueue JumpAction {}
```

Parameters: `{}`.

### Positional syntax

```text
/lattivium <Bot> enqueue JumpAction
```

## LocalNavigationFlow

Navigate to a position in the Bot's current dimension.

### Command

```text
/lattivium Worker enqueue LocalNavigationFlow {"target":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `target` | `object` | `Required` |  |
| `target.x` | `number` | `Required` |  |
| `target.y` | `number` | `Required` |  |
| `target.z` | `number` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue LocalNavigationFlow <x> <y> <z>
```

## LookAction

Look at a world position.

### Command

```text
/lattivium Worker enqueue LookAction {"target":{"x":0,"y":65,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `maxAttempts` | `integer` | `3` | minimum: 1 |
| `target` | `object` | `Required` |  |
| `target.x` | `number` | `Required` |  |
| `target.y` | `number` | `Required` |  |
| `target.z` | `number` | `Required` |  |
| `toleranceDegrees` | `number` | `1.5` | minimum: 0 |

### Positional syntax

```text
/lattivium <Bot> enqueue LookAction <x> <y> <z> [toleranceDegrees maxAttempts]
```

## MineBlockFlow

Mine one block under construction safety and drop rules.

### Command

```text
/lattivium Worker enqueue MineBlockFlow {"target":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `target` | `object` | `Required` |  |
| `target.x` | `number` | `Required` |  |
| `target.y` | `number` | `Required` |  |
| `target.z` | `number` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue MineBlockFlow <x> <y> <z>
```

## MouseAction

Apply a mouse button input.

### Command

```text
/lattivium Worker enqueue MouseAction {"button":"RIGHT","mode":"ONCE"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `button` | `string` | `Required` | `LEFT`, `RIGHT` |
| `mode` | `string` | `Required` | `ONCE`, `CONTINUOUS` |

### Positional syntax

```text
/lattivium <Bot> enqueue MouseAction <LEFT|RIGHT> <ONCE|CONTINUOUS>
```

## MoveAction

Hold directional input for a fixed number of ticks; does not find a path.

### Command

```text
/lattivium Worker enqueue MoveAction {"direction":"FORWARD","ticks":20}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `direction` | `string` | `Required` | `FORWARD`, `BACKWARD`, `LEFT`, `RIGHT` |
| `sprint` | `boolean` | `false` |  |
| `strength` | `number` | `1` | minimum: 0; maximum: 1 |
| `ticks` | `integer` | `Required` | minimum: 1; maximum: 2.14748e+09 |

### Positional syntax

```text
/lattivium <Bot> enqueue MoveAction <FORWARD|BACKWARD|LEFT|RIGHT> <ticks> [strength [sprint]]
```

## OpenContainerFlow

Approach and open a container (legacy command name).

### Command

```text
/lattivium Worker enqueue OpenContainerFlow {"target":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `target` | `object` | `Required` |  |
| `target.x` | `integer` | `Required` |  |
| `target.y` | `integer` | `Required` |  |
| `target.z` | `integer` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue OpenContainerFlow <x> <y> <z>
```

## PortalJourneyFlow

Traverse the specified portal route and clear the exit; target is a route-selection hint.

### Command

```text
/lattivium Worker enqueue PortalJourneyFlow {"destinationDimension":"minecraft:the_nether","entrance":{"x":0,"y":64,"z":0},"exit":{"x":0,"y":129,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `destinationDimension` | `string` | `Required` |  |
| `entrance` | `object` | `Required` |  |
| `entrance.x` | `integer` | `Required` |  |
| `entrance.y` | `integer` | `Required` |  |
| `entrance.z` | `integer` | `Required` |  |
| `exit` | `object` | `Required` |  |
| `exit.x` | `integer` | `Required` |  |
| `exit.y` | `integer` | `Required` |  |
| `exit.z` | `integer` | `Required` |  |
| `target` | `optional` | `null` | Route-selection hint; travel ends after clearing the portal exit |

### Positional syntax

```text
/lattivium <Bot> enqueue PortalJourneyFlow <destinationDimension> <entranceX> <entranceY> <entranceZ> <exitX> <exitY> <exitZ> [targetX targetY targetZ]
```

## PrepareAndExcavatePerimeterFlow

Build a four-sided sand perimeter, dry scaffold shaft, road and workstation; then fill liquids and excavate the inner square layer by layer before returning to the workstation. sealBottom authorizes permanent isolation directly below the excavation; autonomousSupplies maintains layer materials and acquires extra empty depot boxes through shared supply flows.

### Command

```text
/lattivium Worker enqueue PrepareAndExcavatePerimeterFlow {"bottomY":47,"innerMin":{"x":0,"y":62,"z":0},"size":16,"topY":62}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `autonomousSupplies` | `boolean` | `false` |  |
| `bottomY` | `integer` | `Required` |  |
| `drainageMode` | `optional` | `null` |  |
| `headroom` | `integer` | `3` | minimum: 2; maximum: 6 |
| `innerMin` | `object` | `Required` |  |
| `innerMin.x` | `integer` | `Required` |  |
| `innerMin.y` | `integer` | `Required` |  |
| `innerMin.z` | `integer` | `Required` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `reuseSandWall` | `boolean` | `false` |  |
| `sealBottom` | `boolean` | `false` |  |
| `size` | `integer` | `Required` | minimum: 6; maximum: 32 |
| `stagingAreas` | `array` | `[]` | minItems: 0; maxItems: 16 |
| `stagingAreas[].x` | `integer` | `Required` |  |
| `stagingAreas[].y` | `integer` | `Required` |  |
| `stagingAreas[].z` | `integer` | `Required` |  |
| `topY` | `integer` | `Required` |  |

## PreparePerimeterInfrastructureFlow

Build a sand perimeter around a 6-, 12-, 16- or 32-block inner square, isolate and convert one west-edge sand column into a dry scaffold shaft, then build a permanent concrete road and outside workstation. Wall height is at most 96 blocks. The Bot carries construction supplies; interior excavation has a separate entry.

### Command

```text
/lattivium Worker enqueue PreparePerimeterInfrastructureFlow {"bottomY":47,"innerMin":{"x":0,"y":62,"z":0},"size":16,"topY":62}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `bottomY` | `integer` | `Required` |  |
| `headroom` | `integer` | `3` | minimum: 2; maximum: 6 |
| `innerMin` | `object` | `Required` |  |
| `innerMin.x` | `integer` | `Required` |  |
| `innerMin.y` | `integer` | `Required` |  |
| `innerMin.z` | `integer` | `Required` |  |
| `mode` | `string` | `"REAL"` | `REAL`, `DEBUG`, `SOURCE_PRESERVING_DEBUG` |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `reuseSandWall` | `boolean` | `false` |  |
| `size` | `integer` | `Required` | minimum: 6; maximum: 32 |
| `stagingAreas` | `array` | `[]` | minItems: 0; maxItems: 16 |
| `stagingAreas[].x` | `integer` | `Required` |  |
| `stagingAreas[].y` | `integer` | `Required` |  |
| `stagingAreas[].z` | `integer` | `Required` |  |
| `topY` | `integer` | `Required` |  |

## PreparePlatformTask

Clear above min.y and build a platform. foundationDepth=1 authorizes one layer below the floor for water landing or floor-plant footing, with separate material and placement receipts.

### Command

```text
/lattivium Worker enqueue PreparePlatformTask {"max":{"x":4,"y":66,"z":6},"min":{"x":0,"y":63,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `foundationDepth` | `integer` | `0` | minimum: 0; maximum: 1 |
| `material` | `string` | `"minecraft:white_concrete"` |  |
| `max` | `object` | `Required` |  |
| `max.x` | `integer` | `Required` |  |
| `max.y` | `integer` | `Required` |  |
| `max.z` | `integer` | `Required` |  |
| `min` | `object` | `Required` |  |
| `min.x` | `integer` | `Required` |  |
| `min.y` | `integer` | `Required` |  |
| `min.z` | `integer` | `Required` |  |

## PrepareSiteInfrastructureTask

Within explicitly admitted chunk coordinates, survey and freeze one liquid-free edge shaft, a permanent one-wide road and an air-volume workstation. Build the facilities and verify a native station-to-shaft-bottom round trip. No local manifest files or implicit chunk expansion are used.

### Command

```text
/lattivium Worker enqueue PrepareSiteInfrastructureTask {"admittedChunks":[{"x":-1,"z":-1},{"x":-1,"z":0},{"x":-1,"z":1},{"x":0,"z":-1},{"x":0,"z":0},{"x":0,"z":1},{"x":1,"z":-1},{"x":1,"z":0},{"x":1,"z":1}],"surfaceOrigin":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `admittedChunks` | `array` | `Required` | minItems: 1; maxItems: 81 |
| `admittedChunks[].x` | `integer` | `Required` | minimum: -1.875e+06; maximum: 1.875e+06 |
| `admittedChunks[].z` | `integer` | `Required` | minimum: -1.875e+06; maximum: 1.875e+06 |
| `emptyBoxes` | `integer` | `0` | minimum: 0; maximum: 16 |
| `fillStock` | `integer` | `0` | minimum: 0; maximum: 1728 |
| `headroom` | `integer` | `4` | minimum: 2; maximum: 6 |
| `material` | `string` | `"minecraft:white_concrete"` |  |
| `outputBoxes` | `integer` | `4` | minimum: 2; maximum: 8 |
| `sandStock` | `integer` | `0` | minimum: 0; maximum: 1728 |
| `scaffoldStock` | `integer` | `0` | minimum: 0; maximum: 1728 |
| `surfaceOrigin` | `object` | `Required` |  |
| `surfaceOrigin.x` | `integer` | `Required` |  |
| `surfaceOrigin.y` | `integer` | `Required` |  |
| `surfaceOrigin.z` | `integer` | `Required` |  |

## PrepareWorkstationFlow

Prepare a workstation outside an excavation area and stock its containers. foundationDepth=1 additionally authorizes a single layer of water-landing or floor-plant foundations below the floor.

### Command

```text
/lattivium Worker enqueue PrepareWorkstationFlow {"excavationMax":{"x":4,"y":64,"z":4},"excavationMin":{"x":0,"y":60,"z":0},"origin":{"x":8,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `emptyBoxes` | `integer` | `4` | minimum: 0; maximum: 16 |
| `excavationMax` | `object` | `Required` |  |
| `excavationMax.x` | `integer` | `Required` |  |
| `excavationMax.y` | `integer` | `Required` |  |
| `excavationMax.z` | `integer` | `Required` |  |
| `excavationMin` | `object` | `Required` |  |
| `excavationMin.x` | `integer` | `Required` |  |
| `excavationMin.y` | `integer` | `Required` |  |
| `excavationMin.z` | `integer` | `Required` |  |
| `fillBlocks` | `integer` | `16` | minimum: 0; maximum: 1728 |
| `floor` | `string` | `""` |  |
| `foundationDepth` | `integer` | `0` | minimum: 0; maximum: 1 |
| `headroom` | `integer` | `4` | minimum: 2; maximum: 6 |
| `origin` | `object` | `Required` |  |
| `origin.x` | `integer` | `Required` |  |
| `origin.y` | `integer` | `Required` |  |
| `origin.z` | `integer` | `Required` |  |
| `outputBoxes` | `integer` | `2` | minimum: 2; maximum: 8 |
| `sand` | `integer` | `16` | minimum: 0; maximum: 1728 |
| `scaffolding` | `integer` | `16` | minimum: 0; maximum: 1728 |

## ResumeExcavateSiteTask

Resume a site excavation checkpoint or verify an already completed site. Partial workstation and scaffold assembly require reconciliation.

### Command

```text
/lattivium Worker enqueue ResumeExcavateSiteTask {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `taskId` | `string` | `Required` |  |

## ResumeExcavation

Resume excavation from a saved task UUID in this world.

### Command

```text
/lattivium Worker enqueue ResumeExcavation {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `taskId` | `string` | `Required` | Excavation checkpoint UUID |

## ResumeLayeredExcavation

Continue a cancelled standalone layered task from its active Area checkpoint. Unsettled supply, surface clearance and bottom isolation require reconciliation.

### Command

```text
/lattivium Worker enqueue ResumeLayeredExcavation {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `taskId` | `string` | `Required` |  |

## ResumePerimeterExcavation

Continue the original whole perimeter task after cancellation during excavation. Retains infrastructure, acquisition and production history; refuses unsettled obligations.

### Command

```text
/lattivium Worker enqueue ResumePerimeterExcavation {"taskId":"00000000-0000-0000-0000-000000000001"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `taskId` | `string` | `Required` |  |

## SelectHotbarAction

Select a zero-based hotbar slot.

### Command

```text
/lattivium Worker enqueue SelectHotbarAction {"slot":0}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `slot` | `integer` | `Required` | minimum: 0; maximum: 8 |

### Positional syntax

```text
/lattivium <Bot> enqueue SelectHotbarAction <zeroBasedSlot>
```

## TransferItemsFlow

Transfer an exact item count through the currently open menu.

### Command

```text
/lattivium Worker enqueue TransferItemsFlow {"count":64,"direction":"WITHDRAW","item":"minecraft:stone"}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `count` | `integer` | `Required` | minimum: 1 |
| `direction` | `string` | `Required` | `DEPOSIT`, `WITHDRAW` |
| `item` | `string` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue TransferItemsFlow <DEPOSIT|WITHDRAW> <item> <count>
```

## TravelToFlow

Travel to destination feet in any dimension using Atlas portal routes and local navigation.

### Command

```text
/lattivium Worker enqueue TravelToFlow {"dimension":"minecraft:overworld","target":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `dimension` | `string` | `Required` | Loaded server dimension identifier |
| `target` | `object` | `Required` | Bot feet; arrival within 0.75 blocks of the bottom center |
| `target.x` | `integer` | `Required` |  |
| `target.y` | `integer` | `Required` |  |
| `target.z` | `integer` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue TravelToFlow <dimension> <x> <y> <z>
```

## UseFlow

Approach and naturally right-click a block.

### Command

```text
/lattivium Worker enqueue UseFlow {"target":{"x":0,"y":64,"z":0}}
```

### Parameters

| Field | Type | Default | Constraints |
| --- | --- | --- | --- |
| `target` | `object` | `Required` |  |
| `target.x` | `integer` | `Required` |  |
| `target.y` | `integer` | `Required` |  |
| `target.z` | `integer` | `Required` |  |

### Positional syntax

```text
/lattivium <Bot> enqueue UseFlow <x> <y> <z>
```
