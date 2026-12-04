---
ns: PED
confidence: rage.tools estimate low
---
## _SET_POP_CLOCK_TIME_OVERRIDE

```c
// 0x30C5016110C16335
void _SET_POP_CLOCK_TIME_OVERRIDE(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BDB220",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: validates h/m/s like SET_CLOCK_TIME, stores them at 0x14926ac90 and sets enable 0x14926aca0; twin _CLEAR_POP_CLOCK_TIME_OVERRIDE. Club scripts pass 20,0,0 beside _SET_POP_CONTROL_SPHERE. Consumer untraced."
}
```
