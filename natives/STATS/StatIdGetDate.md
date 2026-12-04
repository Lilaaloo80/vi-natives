---
ns: STATS
aliases: ["_STAT_ID_GET_DATE"]
confidence: rage.tools exe-ghidra-official
---
## STAT_ID_GET_DATE

```c
// 0x870F945DF6893C47
BOOL STAT_ID_GET_DATE(Any* statId, Any* outValue, int numFields);
```

## Parameters
* **statId**:
* **outValue**:
* **numFields**:

## Return value

## Research
```json
{
 "rva": "0x04463D20",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Resolves the stat id like STAT_ID_GET_INT, then service vfunc +0x58 reads into the out pointer with a field count (1 or 4 as GTA V STAT_GET_DATE); returns bool, scripts default on false. Sits between STAT_ID_GET_BOOL and _FLOAT."
}
```
