---
ns: MISC
aliases: ["_UPDATE_DEREGISTER_SCRIPT_AREA"]
confidence: rage.tools iter2-medium
---
## _UNTRACK_SCRIPT_AREA

```c
// 0x24043B60EEECCDDF
BOOL _UNTRACK_SCRIPT_AREA(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C17DE0",
 "calls": 54,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Swap-removes the id from list +0xb0/+0xb8 of script area manager 0x1492c7410 that _REGISTER_SCRIPT_AREA appends to; true if found. Scripts pass _TAG_GET_AREA ids. Unregister twin breaks window (> _UNTRACK_ENTITY_DAMAGE_EVENTS)."
}
```
