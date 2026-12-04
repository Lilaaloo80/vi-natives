---
ns: ENTITY
confidence: rage.tools estimate low
---
## _TOGGLE_ENTITY_TARGET_FLAG

```c
// 0x7147E84E70E04AF7
void _TOGGLE_ENTITY_TARGET_FLAG(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C17840",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: targeting component 0x3b (created when true) bit 1 of second flag word +0x14, reason 0x21; bit 0 of that word is _SET_ENTITY_TARGET_ASSIST_ENABLED. Script sets it on a door object, clears on cleanup. Sits after SUPPRESS_SHOCKING_EVENTS_NEXT_FRAME."
}
```
