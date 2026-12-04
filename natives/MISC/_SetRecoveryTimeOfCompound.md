---
ns: MISC
aliases: ["_SET_RESPAWN_TIME_OF_COMPOUND"]
confidence: rage.tools estimate low
---
## _SET_RECOVERY_TIME_OF_COMPOUND

```c
// 0x83CD1CF74C1DBDBA
void _SET_RECOVERY_TIME_OF_COMPOUND(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15D30",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: compound record (find-or-create 142afa5f0) int +0x18 = value; setter twin of 0x5CF9. shared passes per-compound times. Sorts after _SET_PORTABLE_ENTITY_STEALABLE, before _SET_ROUTE_IN_GPS_SLOT_ENABLED."
}
```
