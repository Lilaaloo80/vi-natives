---
ns: POPULATION
aliases: ["_CLEAR_AMBIENT_POPULATION_TYPE"]
confidence: rage.tools iter2-medium
---
## _CLEAR_ALL_AMBIENT_POPULATION_OF_TYPE

```c
// 0x7AF79158288C46A1
void _CLEAR_ALL_AMBIENT_POPULATION_OF_TYPE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FCF70",
 "calls": 85,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(type<4) sets pending-clear byte 0x149E2566C+type that _ENABLE_AMBIENT_POPULATION_TYPE (same 0..3 enum) clears; scripts call it after disabling road population/type 0. Sorts _CLEAR_ACTIVE_PLAYER_ENTRIES < x < _CLEAR_ALL_AMBIENT_SPAWN_GROUPS."
}
```
