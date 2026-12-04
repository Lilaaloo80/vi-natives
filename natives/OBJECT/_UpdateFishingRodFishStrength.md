---
ns: OBJECT
aliases: ["_UPDATE_ENTITY_BURN_RATE"]
confidence: rage.tools estimate low
---
## _UPDATE_FISHING_ROD_FISH_STRENGTH

```c
// 0x13271B19192BEE83
void _UPDATE_FISHING_ROD_FISH_STRENGTH(Entity p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A96BA0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: rod extension 0xF8C4FCF4 float +0x94 = value (tension is +0x98). story000 struggle loop feeds a value decaying by 0.9 and halves it when the player blackboard is 'Tired'"
}
```
