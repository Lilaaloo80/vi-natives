---
ns: MISC
aliases: ["_SET_UNLOCKED_BY_GUID"]
confidence: rage.tools estimate low
---
## _SET_UNLOCKED_FOR_GUID

```c
// 0x7467DC6EF5A16C74
void _SET_UNLOCKED_FOR_GUID(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A918B0",
 "calls": 92,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: content record (0x14a922c08) with lock flag +0x24 bit0: adds/removes guid in set 0x147bd6168, notifies. Getter 0x4EF42D; 0x2BAF only queues lock-flagged content in that set. Missions save, clear, restore it."
}
```
