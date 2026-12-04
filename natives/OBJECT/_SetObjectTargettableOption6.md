---
ns: OBJECT
aliases: ["SET_OBJECT_SPEED_BOOST_AMOUNT"]
confidence: rage.tools estimate low
---
## _SET_OBJECT_TARGETTABLE_OPTION_6

```c
// 0x59989637210610E8
void _SET_OBJECT_TARGETTABLE_OPTION_6(Object p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C175D0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: targeting component 0x3b (created on demand) flag +0x10 bit 0x800, the bit _SET_ENTITY_TARGETTABLE maps from mask bit 6 (64). Scripts clear it beside _SET_ENTITY_TARGETTABLE(e,1,4096). Between _SET_OBJECT_TARGETTABLE_FOCUS and SET_OBJECT_TARGETTABLE."
}
```
