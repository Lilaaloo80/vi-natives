---
ns: MISC
aliases: ["_ADD_SCRIPT_AREA_TAG"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_SCRIPT_AREA_EVENT_TRIGGER

```c
// 0x8077C1877E7F2923
void _SET_SCRIPT_AREA_EVENT_TRIGGER(int area, Hash trigger);
```

## Parameters
* **area**:
* **trigger**:

## Research
```json
{
 "rva": "0x03C1A810",
 "calls": 2076,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "143c1c990: finds or creates the area's 0x9c extension and adds the hash to its list; shares callees with _CLEAR_SCRIPT_AREA_EVENT_TRIGGER, which scripts call as its opposite (if on 8077(area, h) else CLEAR(area, h)); 0x02A5 tests it."
}
```
