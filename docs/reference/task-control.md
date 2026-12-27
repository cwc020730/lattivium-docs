# 控制 Bot

`/ltv` 是 `/lattivium` 的简写。默认权限等级 2。先用 `/ltv schema` 查看入口，再用 `/ltv schema BuildSchematicFlow` 查看参数。

## 排队与插队

- `/ltv Worker enqueue DelayTask 200`：排到队尾，等待 200 游戏刻。
- `/ltv Worker interrupt DelayTask 20`：暂停原工作，优先执行 20 刻等待。插队任务退出后，原工作可以接续。

## 查看进度

```text
/ltv Worker status
/ltv Worker inventory
```

`status` 显示队列状态。建造时可看到阶段、已处理格数和当前操作，例如 `state=RUNNING task=BuildSchematicFlow phase=SUPPLY cells=0/9`。取料期间格数不增长。空闲时查看 `last`，失败时查看 `reason`；查询不需要任务 UUID。

## 暂停、继续与取消

```text
/ltv Worker pause
/ltv Worker resume
/ltv Worker cancel
```

暂停会保留队列；继续不会重新提交。取消针对当前队首（可能是子步骤），不清空整个队列，也不撤销世界变更。操作后再次查询状态。关服前请查阅[恢复与排错](../guide/recovery)。
