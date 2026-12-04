---
ns: MISC
aliases: ["_SET_ELEVATOR_FLOOR_REQUEST"]
confidence: rage.tools estimate low
---
## _SET_ELEVATOR_FLOOR_OVERRIDE

```c
// 0xCAD100DE1C1D6C98
void _SET_ELEVATOR_FLOOR_OVERRIDE(int p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C1A610",
 "calls": 43,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes int floor to elevator state +0xa4 and bool to +0xa8; scripts call (e,2,1)/(e,0,1) after _SUMMON_ELEVATOR_TO_FLOOR with player control disabled and (e,-1,0) to clear. First of four _SET_ELEVATOR_* setters in order; consumer of +0xa4 not traced."
}
```
