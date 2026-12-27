# 原理图施工

首次使用请先试[九格石台](../guide/start)。本入口接受 1–8,192 个非空气格，最大跨度 64×36×64，累计解码不超过 65,536 格。范围内仍需每种方块及其状态都被支持。建议先选普通完整方块；带轴向原木、半砖或楼梯的朝向由 Servux 精准放置处理。不要依赖导入任意容器内容或复杂多格结构。

## 已有平地

将文件放入当前世界的 `schematics/`。替换文件名和原点绝对坐标。原点不一定是最低角。原点位于 Bot 当前维度；取料路线可能跨维度。

```text
/ltv Worker enqueue BuildSchematicFlow pad.litematic 6 -60 0
```

## 简单削坡

复用[石台示例](../guide/start)和同一座仓库。在有坚实地面的第二块空地上，施工范围为 X=6–8、Z=5–7、Y=−60。先在 (6, −60, 5) 和 (7, −60, 5) 各放一块泥土，其余七格留空。站在施工区外、仓库旁，生成一名新的空包 Bot。换场地时同步修改原点。

下例授权清理蓝图范围内的阻挡物，可能拆除已有方块。仅在核对范围后使用，先备份存档。外部临设、隔水和放水不包含在这项授权内。

```text
/player Slope spawn
/gamemode survival Slope
/ltv Slope inventory
/ltv Slope enqueue BuildSchematicFlow {"file":"pad.litematic","origin":{"x":6,"y":-60,"z":5},"prepareSite":true}
/ltv Slope status
```

看到 `last=BuildSchematicFlow:SUCCEEDED` 后核对：两块泥土已清掉，九格均为石头，外围一圈不变。连续完成两个示例，箱里的 32 块石头应剩 14 块。

详细参数见 [BuildSchematicFlow](../reference/flows#buildschematicflow)。

## 近处取不到，换仓再建

在同一和平超平坦测试世界里，保留有苹果的箱子。将 <a href="/lattivium-docs/alt.litematic" download="alt.litematic">alt.litematic</a> 放进当前世界的 `schematics/`。这次用**白色混凝土**，预留 X=−9…−7、Z=−8…−6、Y=−60 的空地。只在空白测试区域复现。

准备三个木桶，各放 16 块普通白色混凝土。两个相邻木桶悬空，坐标为 (−3, −50, 0) 和 (−3, −50, 1)；第三个放在步行可达的 (−27, −60, 0)。保持区块加载并等待 Atlas 扫描。使用默认来源权重，不给鞘翅，不提供其他白色混凝土。

```text
/player RoofAlpha spawn at 0 -60 0
/gamemode survival RoofAlpha
/ltv RoofAlpha inventory
/ltv RoofAlpha enqueue BuildSchematicFlow alt.litematic -9 -60 -8
/ltv RoofAlpha status
```

实测两个高处木桶仍各有 16 块，地面木桶剩 7 块，目标九格均为白色混凝土。日志出现导航失败后，任务仍可换仓成功。以任务终态为准；登记了库存并不保证一定有路可走。
