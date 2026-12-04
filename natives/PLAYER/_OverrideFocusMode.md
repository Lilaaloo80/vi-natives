---
ns: PLAYER
confidence: rage.tools estimate low
---
## _OVERRIDE_FOCUS_MODE

```c
// 0x0CF3C62C507E765A
void _OVERRIDE_FOCUS_MODE(BOOL p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045041A0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: ref-counted push/pop of global override (toggle ? mode : -1, count 0x1478b1a38); on change calls vfunc +0x120 of the local player's active special ability when its type is 2. Twin of 0x924B (type 9). billionairepickup (1,0)/(0,0)."
}
```
