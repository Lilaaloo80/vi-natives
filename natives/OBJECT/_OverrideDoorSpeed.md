---
ns: OBJECT
confidence: rage.tools iter2-stub
---
## _OVERRIDE_DOOR_SPEED

```c
// 0xBF05E2EF908F9B47
void _OVERRIDE_DOOR_SPEED(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD4CD0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Stub: resolves the door (140686700) and its entity component, then returns with no effect; the int is dropped (compiled out). syntheticslab calls (door, 100) right after _SET_DOOR_OPEN_RATIO. Name from call shape only."
}
```
