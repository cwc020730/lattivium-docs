# 从空背包到第一座石台

在一个安全的测试存档里，让 Bot 自己去箱子取料，铺出 3×3 石台。示例使用和平难度、可步行的平地和普通石头，无需给 Bot 塞物资。

## 安装两个服务端模组

| 下载 | 放进服务端 `mods/` 的文件 |
| --- | --- |
| [Lattivium 1.1.0-alpha.3](https://github.com/cwc020730/Lattivium/releases/tag/v1.1.0-alpha.3) | `lattivium-1.1.0-alpha.3.jar` |
| [Atlas 0.1.23](https://github.com/cwc020730/LattiviumAtlas/releases/tag/v0.1.23) | `lattivium-atlas-0.1.23.jar` |

需要两个仓库的读取权限。请下载 Releases 的 JAR，移走旧版本；不要把源码包或带 `-sources` 的文件放进游戏。

**从 alpha.2 或更早版本升级？** 先停服，移走旧的主模组 JAR，保留 Atlas 0.1.23。新版 Fabric ID 为 `lattivium`。如需沿用旧设置，请在首次启动前将主模组的旧配置文件改名为 `config/lattivium.json`；否则会按默认值创建新文件。

- 服务端：Minecraft 1.21.11、Java 21+、Fabric Loader 0.19.3 或更高版本。
- 同时安装匹配的 Fabric API 和 Carpet 1.4.194 或更高版本。测试组合为 Fabric API 0.141.4+1.21.11、Carpet 1.4.194、Servux 0.9.9。带朝向的精准放置需要 Servux。
- 重启 Minecraft 服务端。用有权限的管理员账户执行以下指令。游戏内保留斜杠，服务端控制台省略斜杠。

## 1 · 让 Atlas 看见仓库

在平地旁放一个能打开的普通箱子，备好 32 块石头、两组苹果、铁镐和铁锹。不要连接漏斗或使用受保护容器。留在附近，让区块保持加载。

```text
/lattiviumatlas status
```

首次进入时数据库可能还在启动。区块加载满 6,000 游戏刻（正常速度约 5 分钟）后才轮到周期扫描。看 `scan.completedChunks` 是否在增加，检查 `scan.failed`。扫描数不是箱子库存清单。开局只需让这个仓库被识别，不用等全世界扫描完。

## 2 · 生成 Bot，确认可以控制

站在仓库旁、施工范围外。以下按游戏内执行；控制台请改用 `player Worker spawn at 0 -60 0` 并换成安全的出生坐标。若已有在线 Bot，跳过第一行并把名字换成它的名字。

```text
/player Worker spawn
/gamemode survival Worker
/ltv Worker inventory
/ltv Worker enqueue DelayTask 200
/ltv Worker pause
/ltv Worker status
/ltv Worker resume
/ltv Worker cancel
```

在 10 秒内暂停等待任务，确认看到 `PAUSED`。最后两行继续并取消等待，先确认队列空闲再开始建造。若从控制台生成假人，尤其要检查生存模式。

## 3 · 放置九块石头

<a href="/lattivium-docs/pad.litematic" download="pad.litematic">下载示例 pad.litematic</a>，放到服务端当前存档的 `schematics/`，例如 `world/schematics/pad.litematic`。这不是服务端根目录下 Servux 的同名文件夹。

选一片空地。把下例的 `6 -60 0` 改成石台第一个方块的绝对坐标，下面要有地面。示例从原点沿 X、Z 正方向各占 3 格。先确认这九格都是空气。

```text
/ltv Worker enqueue BuildSchematicFlow pad.litematic 6 -60 0
/ltv Worker status
```

`Accepted` 表示收到任务。施工期间可重复查询状态，看到 `phase=SUPPLY` 时 Bot 正在取料。完成后应看到 `last=BuildSchematicFlow:SUCCEEDED`，空背包开局时箱内石头从 32 减到 23，地面多出 9 块石头。

**旧存档还在要求几千枚烟花？** 停服后检查 `config/lattivium.json`。新安装默认 `"fireworkSupplyMode": "AUTO"`，手动改名沿用的配置里可能仍是 `FIXED`。近距离试用建议切换为 `AUTO`。

下一步：[简单削坡与换仓建造](../construction/schematic) · [任务控制](../reference/task-control) · [排错](./recovery)
