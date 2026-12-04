---
ns: OBJECT
aliases: ["_REGISTER_ON_DOOR_ACTION"]
confidence: rage.tools estimate low
---
## _REGISTER_ON_DOOR_ENTITY_CHANGED

```c
// 0xF0959BCF3DE80019
void _REGISTER_ON_DOOR_ENTITY_CHANGED(int p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD5960",
 "calls": 60,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: (door, delegate) bumps door count +0x28 and appends to list 0x147c229e0, the list _UNREGISTER_DOOR_ENTITY_HANDLER clears. Callbacks get (..,door,int) and act on p4==0 only. Sorts _REGISTER_ON_ANY_DOOR_EVENT < x < 0x8D48 (+0x27)."
}
```
