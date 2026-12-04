---
ns: GRAPHICS
confidence: rage.tools iter1-medium
---
## _OVERRIDE_PROP_VISIBILITY_GROUP

```c
// 0x7CCAEC052B6D8675
void _OVERRIDE_PROP_VISIBILITY_GROUP(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C0F9D0",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C0F9D0->0x03C2AD80: looks up groupHash via 0x141616bc0 in 0x147528990, writes +0x2c, recurses child groups (0x1418e30f0) and sets item bit 0 in 0x1475289b0 (0x1418e3180). Base twin of 0x03C0F970 (_ITEM); 8 mission calls. Not MOVE_VEHICLE_DECALS."
}
```
