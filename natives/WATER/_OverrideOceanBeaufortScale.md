---
ns: WATER
aliases: ["_SET_OVERRIDE_BEAUFORT_SCALE"]
confidence: rage.tools iter1-high
---
## _OVERRIDE_OCEAN_BEAUFORT_SCALE

```c
// 0x077EC09603F21411
void _OVERRIDE_OCEAN_BEAUFORT_SCALE(int level, BOOL toggle);
```

## Parameters
* **level**:
* **toggle**:

## Research
```json
{
 "rva": "0x04A8C360",
 "calls": 23,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A8C360(impl 0x4aa5b40) accepts Beaufort -1..12 (-1 clears 0x14a9228f0, 0..12 sets fRam14a9228f4 and recomputes JONSWAP ocean wave spectrum: g=9810, pow(-1/3), pow(-0.11)); called in boatchase/boattogym scripts. Region 20 WATER TU, true O..P band (MODIFY..RAISE)."
}
```
