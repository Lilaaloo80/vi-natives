---
ns: GRAPHICS
aliases: ["_BLOCK_PICKUP_OBJECT_LIGHT", "_BLOCK_PICKUP_PLACEMENT_LIGHT"]
confidence: rage.tools iter1-official
---
## BLOCK_PICKUP_PLACEMENT_LIGHT

```c
// 0xEE61E22EAF3EBCD7
void BLOCK_PICKUP_PLACEMENT_LIGHT(Object p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C05E20",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C05E20->0x03c36680 resolves Pickup placement (SharedBy5_RemovePickup), sets bit 1 at +0x24 (0x143342320) & pickup light comp +0x174=2/0 (w/ Object fallback); exact RDR3 GRAPHICS::BLOCK_PICKUP_PLACEMENT_LIGHT(Pickup,BOOL) in BEGIN_TAKE_HIGH_QUALITY_PHOTO..CLEAR_ENTITY win. [RDR2 same native: _BLOCK_PICKUP_OBJECT_LIG"
}
```
