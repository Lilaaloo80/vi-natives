---
ns: PLAYER
aliases: ["UNREGISTER_PLAYER_ACTIVITY"]
confidence: rage.tools iter2-medium
---
## _UNLOCK_PLAYER_ACTIVITY_FLAGS

```c
// 0xC0A47B91D6754971
void _UNLOCK_PLAYER_ACTIVITY_FLAGS(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450A4B0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Player manager 0x14a94b7a8 +0x178 &= ~flags; exact clear twin of _BLOCK_PLAYER_ACTIVITY_FLAGS (|= flags on the same word). story000 passes 2048 when its ref count falls to 0, after setting it with the block twin."
}
```
