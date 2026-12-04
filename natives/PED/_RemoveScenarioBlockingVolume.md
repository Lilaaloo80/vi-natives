---
ns: PED
aliases: ["REMOVE_SCENARIO_BLOCKING_VOLUME"]
confidence: rage.tools estimate low
---
## _REMOVE_SCENARIO_BLOCKING_VOLUME

```c
// 0x25568505BB137518
void _REMOVE_SCENARIO_BLOCKING_VOLUME(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04460F60",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: erases the 32-bit id from map 147bdb968, the map 0xC219 writes; shared.cs sets p1.f_50 bit 32, drops the id from its list, then calls this. Sorts after REMOVE_SCENARIO_BLOCKING_AREAS; noun inconsistent with 0xC219 and unproven."
}
```
