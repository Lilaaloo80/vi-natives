---
ns: OBJECT
aliases: ["_SET_PROP_DIRT_LEVEL"]
confidence: rage.tools iter2-medium
---
## _SET_OBJECT_DIRT_LEVEL

```c
// 0x5E4DAB1B523144E7
void _SET_OBJECT_DIRT_LEVEL(Object p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C17A10",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Object draw extension (same helper as _RESET_ALL_VEHICLE_DIRT/_SET_MUD_LEVEL_FOR_VEHICLE): sets dirt colour +0x134 from a lookup, defaults +0x154, then stores the float at +0x140 and refreshes via the dirt-intensity helper; one script passes 0.15."
}
```
