---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium
---
## _IS_VEHICLE_BEAT_UP

```c
// 0x9A0C5429826FCC3C
BOOL _IS_VEHICLE_BEAT_UP(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A89E00",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Archetype +0x1e0 class level, lowered by 2 when damage (144fb3e40) exceeds a global or dirt +0xa4 > 0.8, then level < 6 - [0x147c32c40]; inverse of 0x9C80. Scripts pick dialogue about the player's car with it."
}
```
