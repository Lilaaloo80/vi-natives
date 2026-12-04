---
ns: SCRIPT
aliases: ["_SET_COMBAT_TUNING_PRESET"]
confidence: rage.tools iter2-medium
---
## _SET_MODIFIER_PRESET_FOR_SCRIPT

```c
// 0xBC6E96708F707FD3
void _SET_MODIFIER_PRESET_FOR_SCRIPT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04506D90",
 "calls": 75,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Keeps one {script thread, hash} entry per thread at 0x149e256f0 +0xa8/+0xb0 when the hash is in the sorted 48-byte preset table 0x14926a5a8; 0 removes it. 75 calls: missions set a hash at start, 0 at cleanup. Follows _SET_MODIFIER_FOR_AI_WEAPON_DAMAGE."
}
```
