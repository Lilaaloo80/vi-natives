---
ns: POPULATION
confidence: rage.tools exe-ghidra-medium
---
## _REQUEST_POPULATE_AMBIENT_SPAWN_GROUP

```c
// 0xD19125F05C349A7D
void _REQUEST_POPULATE_AMBIENT_SPAWN_GROUP(int group);
```

## Parameters
* **group**:

## Research
```json
{
 "rva": "0x04505960",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(group index): bounds-checks against the spawn group array 0x14a951d08 and calls the populate routine with radius (range+25)^2; scripts get the group from 0xE8A7 at coords, set density 0x3EE8, then call it before INSTANTLY_FILL_VEHICLE_POPULATION"
}
```
