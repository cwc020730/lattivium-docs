# Recovery and troubleshooting

Run `/ltv Worker status`, then check `/ltv Worker inventory`, actual chests and server logs. Avoid resubmitting the same job.

| Symptom | Next step |
| --- | --- |
| `Unknown Bot` | Check the name, login and whether the Bot died. |
| `Construction requires survival mode` | Run `/gamemode survival Worker` and check status before submitting. |
| `Atlas database not ready` | Wait for startup and retry `/lattiviumatlas status`. |
| Missing supplies | Keep the warehouse loaded. Check access, actual contents, source protection and the route. |
| Missing schematic | Check the world’s `schematics/` directory. Use JSON for names with spaces. |
| `FAILED` | Read `reason` and server logs. Inspect installed blocks, borrowed materials and temporary supports before recovering. |

## Before shutdown

`pause` only suspends the running scheduler. Do not count on `BuildSchematicFlow` to survive a restart. For a planned restart, use [BuildSchematicTask](../reference/flows#buildschematictask) from the start. Run `/ltv Worker prepare-building-restart`, then `/ltv Worker building-restart-status`. Wait for `READY` before a normal shutdown. Not every step can be saved.
