---
ns: VEHICLE
aliases: ["_SET_LEVEL_CROSSINGS_ENABLED"]
confidence: rage.tools iter1-medium
---
## _SET_LEVEL_CROSSINGS_DISABLED

```c
// 0x40522ACF0F6C96B9
void _SET_LEVEL_CROSSINGS_DISABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A90250",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04A90250 (1/0): writes bool (args[0]!=0) to global byte 0x14a4b9bf0 (not float SET_LIGHTS_CUTOFF_DISTANCE_TWEAK). introprologue.cs sets 1 beside DELETE_ALL_TRAINS/SET_RANDOM_TRAINS(false) and 0 at cleanup; fits between _SET_LEAVE_ENGINE_RUNNING and _SET_LIABLE_PED_*."
}
```
