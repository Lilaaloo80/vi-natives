---
ns: ENTITY
aliases: ["_REMOVE_ENTITY_CUSTOM_BEHAVIOUR", "_REMOVE_ENTITY_EXTENSION_DATA"]
confidence: rage.tools iter2-medium
---
## _REMOVE_ENTITY_FOOTPATH_TRAIL

```c
// 0x35D23FD0882C75F8
void _REMOVE_ENTITY_FOOTPATH_TRAIL(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C10E90",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Clears bit 0x04 of ped +0xe4c and destroys the trail object of the tracking-trail component (slot 0x14abbf405, as _SET_ENTITY_FOOTPATH_TRAIL_VISIBLE); scripts call it on peds right before _REMOVE_ENTITY_FROM_TRACKING_TRAILS. Damage<NAME<FromCarriable"
}
```
