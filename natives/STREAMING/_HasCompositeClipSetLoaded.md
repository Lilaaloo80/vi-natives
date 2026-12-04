---
ns: STREAMING
aliases: ["HAS_ANIM_SET_LOADED", "_HAS_FACIAL_CLIP_SET_LOADED", "_HAS_CUT_FILE_LOADED"]
confidence: rage.tools iter1-medium
---
## _HAS_COMPOSITE_CLIP_SET_LOADED

```c
// 0xAA54B6477A470FBA
BOOL _HAS_COMPOSITE_CLIP_SET_LOADED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04469520",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04469520->0x0446cac0: hash lookup in 0x14ab73ae8 (shared with _GIVE_PED_GETUP_OVERRIDE), script resource 0x28, 3-way load check in 0x14a02df80; coastguardstealhelis streams 0xE21B9083 in rappel. Not CUTSCENE::HAS_CUT_FILE_LOADED. Sorts HAS_CLIP_SET..HAS_MODEL."
}
```
