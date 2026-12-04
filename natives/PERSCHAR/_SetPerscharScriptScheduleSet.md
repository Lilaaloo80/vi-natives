---
ns: PERSCHAR
aliases: ["_SET_PERSCHAR_SCRIPT_ACTIVITY"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_PERSCHAR_SCRIPT_SCHEDULE_SET

```c
// 0x6878AF0098D7DBAE
void _SET_PERSCHAR_SCRIPT_SCHEDULE_SET(Hash persCharHash, Hash scheduleSet);
```

## Parameters
* **persCharHash**:
* **scheduleSet**:

## Research
```json
{
 "rva": "0x04BDB000",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Perschar record by hash: +0x1c = hash, +0x128 = schedule-set pointer looked up by FUN_1412c2690 (shared with _TASK_USE_SCHEDULE_SET), 0 clears. Called beside _SET_PERSCHAR_SCHEDULE and before _RETASK_PERSISTENT_CHARACTER."
}
```
