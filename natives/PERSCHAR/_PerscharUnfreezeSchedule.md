---
ns: PERSCHAR
confidence: rage.tools iter2-medium
---
## _PERSCHAR_UNFREEZE_SCHEDULE

```c
// 0x2C6092785D4E7007
void _PERSCHAR_UNFREEZE_SCHEDULE(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD3420",
 "calls": 38,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Clears byte +0x41 of the perschar record +0x28, the flag _PERSCHAR_FREEZE_SCHEDULE (0xFDDF) sets while snapshotting the schedule entry +0x10 into +0x44. Scripts call it on release. Sorts right after FREEZE, before _PLAY_ENTITY_FOCUS_TRANSITION."
}
```
