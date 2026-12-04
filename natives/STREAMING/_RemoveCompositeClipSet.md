---
ns: STREAMING
aliases: ["REMOVE_ANIM_SET", "_REMOVE_FACIAL_CLIP_SET", "_REMOVE_CUT_FILE"]
confidence: rage.tools iter1-medium
---
## _REMOVE_COMPOSITE_CLIP_SET

```c
// 0x8FBDCB9F60CB7219
void _REMOVE_COMPOSITE_CLIP_SET(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04469CF0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04469CF0->0x0446bf70: looks up hash in 0x14ab73ae8 (shared with _GIVE_PED_GETUP_OVERRIDE) and releases script resource 0x28 via vf+0xA8; remove twin of 0xAA54/0x8C86 in coastguardstealhelis rappel cleanup. Not CUTSCENE::REMOVE_CUT_FILE."
}
```
