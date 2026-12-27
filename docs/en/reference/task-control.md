# Control a Bot

`/ltv` is short for `/lattivium`. Default permission level: 2. Use `/ltv schema` to list entries and `/ltv schema BuildSchematicFlow` for parameters.

## Queue and interrupt

- `/ltv Worker enqueue DelayTask 200` adds a 200-tick wait to the end of the queue.
- `/ltv Worker interrupt DelayTask 20` suspends current work for a 20-tick wait. The original work can continue after the interruption ends.

## Check progress

```text
/ltv Worker status
/ltv Worker inventory
```

During construction, status includes a phase, cells processed and the active step. For example, `state=RUNNING task=BuildSchematicFlow phase=SUPPLY cells=0/9` means the Bot is collecting supplies. Once idle, check `last` and, on failure, `reason`. No task UUID is required.

## Pause, resume and cancel

```text
/ltv Worker pause
/ltv Worker resume
/ltv Worker cancel
```

Pausing preserves the queue. Resuming does not resubmit. Cancel affects the current head, which may be a child operation. It does not clear the queue or undo world changes. Query status again. See [recovery](../guide/recovery) before stopping the server.
