---
ns: POPULATION
confidence: rage.tools estimate low
---
## _IS_STORY_VEHICLE_IN_ACTIVE_SPAWN_GROUP

```c
// 0x4C2A12F35187DD87
BOOL _IS_STORY_VEHICLE_IN_ACTIVE_SPAWN_GROUP(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04503C90",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: component 0x30023 +0x104 ambient spawn-group index into DAT_14a951d08, then searches that group's entry lists for the vehicle; story000 tests it after 0xF7EA. Twin of 0xF7EA; 'story' noun guessed"
}
```
