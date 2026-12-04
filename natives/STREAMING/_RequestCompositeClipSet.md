---
ns: STREAMING
aliases: ["REQUEST_COLLISION_FOR_MODEL", "_REQUEST_FACIAL_CLIP_SET", "_REQUEST_CUT_FILE"]
confidence: rage.tools iter1-medium
---
## _REQUEST_COMPOSITE_CLIP_SET

```c
// 0x8C866061FC2240D2
void _REQUEST_COMPOSITE_CLIP_SET(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04469EE0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04469EE0->0x0446bc00: looks up hash in 0x14ab73ae8 (+0x80 priority map, shared with _GIVE_PED_GETUP_OVERRIDE) and requests script resource 0x28 via vf+0x98/0x14a02df80; request twin of 0xAA54/0x8FBDCB. Not CUTSCENE::REQUEST_CUT_FILE."
}
```
