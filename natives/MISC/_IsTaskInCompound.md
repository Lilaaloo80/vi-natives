---
ns: MISC
aliases: ["_IS_TERRITORY_FEATURE_AVAILABLE"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_TASK_IN_COMPOUND

```c
// 0xD86239668556F644
BOOL _IS_TASK_IN_COMPOUND(Hash compound, Hash task);
```

## Parameters
* **compound**:
* **task**:

## Return value

## Research
```json
{
 "rva": "0x03C0F020",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "compound record (142ace480) hash map +0x80/+0x88 (0xd0-byte groups, 12-byte keys): returns whether the task hash is a member; scripts test it beside 0x2F2C/0x90D0 over the compound task list"
}
```
