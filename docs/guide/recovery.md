# 恢复与排错

先运行 `/ltv Worker status`，再检查 `/ltv Worker inventory`、实际箱子和服务端日志。不要反复提交相同任务。

| 看到什么 | 如何处理 |
| --- | --- |
| `Unknown Bot` | 确认假人在线，检查名字和是否已死亡。 |
| `Construction requires survival mode` | 执行 `/gamemode survival Worker`，确认状态后再提交。 |
| `Atlas database not ready` | 等待数据库启动，重试 `/lattiviumatlas status`。 |
| 有库存却缺料 | 保持仓库区块加载，核对箱子能否打开、实际库存、来源保护和路线。 |
| 读不到蓝图 | 检查服务端当前存档下的 `schematics/`，文件名含空格时改用 JSON。 |
| `FAILED` | 查看 `reason` 和服务器日志，核对已放方块、借用物资和临设，再决定怎样恢复。 |

## 关服前

`pause` 只暂停当前进程的调度。简单建造入口 `BuildSchematicFlow` 不承诺关服后续建。有计划地停服续建请从一开始就使用 [BuildSchematicTask](../reference/flows#buildschematictask)。用 `/ltv Worker prepare-building-restart` 提交准备请求，查询 `/ltv Worker building-restart-status`，仅在返回 `READY` 后正常停服。不是所有步骤都可保存。
