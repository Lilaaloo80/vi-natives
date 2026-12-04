---
ns: VEHICLE
aliases: ["_CLEAR_ACTIVE_FLAG_FOR_ID", "_CLEANUP_VEHICLE_SETUP"]
confidence: rage.tools iter2-medium
---
## _CLEANUP_BAKED_VEHICLE_SETUP

```c
// 0xCB47A028930DA6E8
void _CLEANUP_BAKED_VEHICLE_SETUP(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7F810",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Clears the in-use byte of every pool 0x14a4a03c8 entry with this id: the release _EQUIP_VEHICLE_SETUP_* do for setups built by _BAKE_VEHICLE_SETUP_*; story script passes its stored id then sets -1. Sorts after 0xEFD6, before _CLEAR_AI_*."
}
```
