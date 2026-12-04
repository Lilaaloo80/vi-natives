---
ns: HUD
aliases: ["_NOTIFY_MAP_AREA_AT_COORD"]
confidence: rage.tools estimate low
---
## _OPEN_LIST_MENU_AT_COORDS

```c
// 0x99E3B31A96BBCDB7
void _OPEN_LIST_MENU_AT_COORDS(Vector3 p0, float p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044C1310",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: queues cmd (vtable 146197d70) with vec3,float,int on the script list-menu queue; shared Method_4 registers page cb 0x26B62001 first; armoredcarrobbery passes a vehicle bone world pos; mode 1 disables back."
}
```
