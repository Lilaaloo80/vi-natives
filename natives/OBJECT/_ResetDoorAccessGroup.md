---
ns: OBJECT
aliases: ["_RESET_DOOR_SETTINGS"]
confidence: rage.tools estimate low
---
## _RESET_DOOR_ACCESS_GROUP

```c
// 0xA2A64F95E82383DD
void _RESET_DOOR_ACCESS_GROUP(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD6170",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: reset twin of 0xC42E: restores the per-door-type default (data +3 -> table 0x147c22948) into +0x106, zeroes +0x107, refreshes state bit 7. Twin noun over exec order vs inferred _RESET_DOOR_ENTITY_FLAG; noun guessed."
}
```
