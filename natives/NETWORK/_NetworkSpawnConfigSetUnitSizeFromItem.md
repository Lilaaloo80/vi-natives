---
ns: NETWORK
confidence: rage.tools iter2-medium
---
## _NETWORK_SPAWN_CONFIG_SET_UNIT_SIZE_FROM_ITEM

```c
// 0x086F87AEE620131E
void _NETWORK_SPAWN_CONFIG_SET_UNIT_SIZE_FROM_ITEM(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C15BA0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "1/0; clears the player-model fields +0x27948 (as SET_PLAYER), finds the key in item table 0x149a631e8 and stores its model bounds extent at +0x28120, the size SET_SIZE_WIDTH writes. Sorts TUNING_FLOAT < x < SET_VEHICLE."
}
```
