---
ns: MISC
confidence: rage.tools iter1-medium
---
## _SET_INSTANCE_PARENT

```c
// 0xB720A727ED600671
void _SET_INSTANCE_PARENT(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8FF70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A8FF70 (2/0): leaf setter 0x144aa1ad0 copies record(h2)+0x04 hash into record(h1)+0x1c in instance pool 0x14a922ec8. gamemodes.cs passes handle from _TRY_GET_HANDLE_FROM_GUID as second arg; sits between _OPTION_FLAG and _STATE in SET_HELI..SET_MISSION."
}
```
