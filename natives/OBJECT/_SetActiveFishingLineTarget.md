---
ns: OBJECT
confidence: rage.tools iter2-medium
---
## _SET_ACTIVE_FISHING_LINE_TARGET

```c
// 0x13BA7A0C119878CD
void _SET_ACTIVE_FISHING_LINE_TARGET(Entity p0, Entity p1, float p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04A8DBF0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "rod extension 0xF8C4FCF4: when target != +0x88, resolves bones of the +0x48 tackle object and the target (ped bone 0x1e63eff8) and links them; story000 calls it after hooking a fish. Window ROLL_UP_WINDOW..SET_ACTIVITY_CALLBACK"
}
```
