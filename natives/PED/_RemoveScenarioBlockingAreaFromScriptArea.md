---
ns: PED
aliases: ["_REMOVE_CONTINUOUS_CLEAR_FROM_SCRIPT_AREA", "_REMOVE_PERSISTENT_CLEAR_FROM_SCRIPT_AREA"]
confidence: rage.tools iter2-medium
---
## _REMOVE_SCENARIO_BLOCKING_AREA_FROM_SCRIPT_AREA

```c
// 0xC82C0A5EEAC6E363
void _REMOVE_SCENARIO_BLOCKING_AREA_FROM_SCRIPT_AREA(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04460E80",
 "calls": 103,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Unlinks and destroys the area's ext 0x98 set by 0x307E, refreshes the area; scripts call it on cleanup beside _REMOVE_GENERATED_POPULATION_CLEAR_VOLUME. Window forces _REMOVE_SCENARIO_ASSET < X < REMOVE_SCENARIO_BLOCKING_AREA (the volume remover)"
}
```
