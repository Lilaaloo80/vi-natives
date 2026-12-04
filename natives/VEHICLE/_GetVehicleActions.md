---
ns: VEHICLE
aliases: ["_GET_VEHICLE_INPUT_STATE", "_TRY_GET_VEHICLE_CONTROL_SCHEME"]
confidence: rage.tools iter2-medium
---
## _GET_VEHICLE_ACTIONS

```c
// 0x6FB8352B1760566E
void _GET_VEHICLE_ACTIONS(Vehicle p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03826A80",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Per-vehicle manager (linked entity +0x10a0, +0x2b40) builds a script array of type_318FCD3F3BA5919C entries (id f_C, state list f_0, current index f_8); gamemodes cycles states, gates by id per player. Noun inferred."
}
```
