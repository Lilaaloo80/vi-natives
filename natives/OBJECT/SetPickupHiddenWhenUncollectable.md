---
ns: OBJECT
confidence: rage.tools exe-ghidra-medium-official
---
## SET_PICKUP_HIDDEN_WHEN_UNCOLLECTABLE

```c
// 0x9EA506425251CEF5
void SET_PICKUP_HIDDEN_WHEN_UNCOLLECTABLE(Entity pickup, BOOL toggle);
```

## Parameters
* **pickup**:
* **toggle**:

## Research
```json
{
 "rva": "0x04C178D0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Pickup resolver/component shared with BLOCK_PICKUP_FROM_PLAYER_COLLECTION and HIDE_PORTABLE_PICKUP_WHEN_DETACHED; toggles bit 0x400000 of the 64-bit pickup flag word +0x28 and refreshes visibility; official name sorts in the Hide..SetPickupNotLootable window"
}
```
