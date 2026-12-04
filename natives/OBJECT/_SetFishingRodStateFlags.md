---
ns: OBJECT
aliases: ["_SET_FISHING_ROD_FLAGS"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_FISHING_ROD_STATE_FLAGS

```c
// 0x0F456975F69039B3
void _SET_FISHING_ROD_STATE_FLAGS(Entity p0, int flags, BOOL toggle);
```

## Parameters
* **p0**:
* **flags**:
* **toggle**:

## Research
```json
{
 "rva": "0x04A8F610",
 "calls": 41,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(rod object or ped, mask, bool): fishing-rod extension 0xF8C4FCF4 +0x2c: each of mask bits 0..11 set to bool; fishing scripts call (player,2048,1/0), (ped,256,0), (ped,128,1)."
}
```
