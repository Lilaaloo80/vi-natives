---
ns: TASK
aliases: ["TASK_CLEAR_LAST_TASK", "_TASK_CLEAR_LAST_TASK"]
confidence: rage.tools estimate low
---
## _TASK_CLEAR_LIST_MENU_ITEMS

```c
// 0x868B9264EC2C9BAA
void _TASK_CLEAR_LIST_MENU_ITEMS();
```

## Research
```json
{
 "rva": "0x044BD260",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: queues an 8-byte cmd (vtable 146197f70) on the list-menu queue; shared Method_12 calls it when count != 0 then sets count = 0 (clear all). TASK_CLEAR prefix forced by window and the _TASK_CLEAR_ITEM_INTERACTION neighbour."
}
```
