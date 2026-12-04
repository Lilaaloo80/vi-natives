---
ns: STREAMING
confidence: rage.tools estimate low
---
## _SET_OVERRIDE_HIGH_SPEED_STREAMING

```c
// 0x03E1D92B25423A35
void _SET_OVERRIDE_HIGH_SPEED_STREAMING(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD7870",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 0x1492dfb70=bool, 0x1492dfb71=1; 14510c590 returns it instead of far-draw/vehicle-cam state (+0xdc/+0xdb, +0xd9) used by LOD/streaming. Scripts pair it with SET_FAR_DRAW_VEHICLES. Twin 0x3DFF clears; noun guessed."
}
```
