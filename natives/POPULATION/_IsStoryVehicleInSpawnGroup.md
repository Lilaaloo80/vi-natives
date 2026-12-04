---
ns: POPULATION
confidence: rage.tools estimate low
---
## _IS_STORY_VEHICLE_IN_SPAWN_GROUP

```c
// 0xF7EA3C00D74A1F86
BOOL _IS_STORY_VEHICLE_IN_SPAWN_GROUP(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04503CF0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: component 0x30023 +0x104 spawn-group index != -1 (the index 0x4C2A dereferences); scripts OR it with _FIND_AMBIENT_SPAWN_GROUP_AT_COORDS != -1. Window IS_STORY_CHARACTER_UNLOCKED..IS_SWITCH_PARTNER"
}
```
