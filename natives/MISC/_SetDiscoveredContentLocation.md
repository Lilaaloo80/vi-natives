---
ns: MISC
aliases: ["_SET_CONTENT_LOCATION_ENABLED", "_SET_DISCOVERY_LOCATION_ENABLED"]
confidence: rage.tools iter2-high
---
## _SET_DISCOVERED_CONTENT_LOCATION

```c
// 0x480014E54CD33903
void _SET_DISCOVERED_CONTENT_LOCATION(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD6C10",
 "calls": 250,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Sets/clears bit 0 of the content-location entry (core shared with _SET_STATE_FLAG_OF_CONTENT_LOCATION), the bit _IS_DISCOVERED_CONTENT_LOCATION reads; scripts check-then-set the pair (76x). Window SET_COMBAT_FLOAT..SET_FAR_DRAW_VEHICLES, before SET_DOOR_*."
}
```
