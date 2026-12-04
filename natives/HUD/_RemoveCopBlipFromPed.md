---
ns: HUD
aliases: ["_REMOVE_PED_FROM_LEGACY_SYSTEM"]
confidence: rage.tools iter1-stub
---
## _REMOVE_COP_BLIP_FROM_PED

```c
// 0x908FD97ABB8ECB62
void _REMOVE_COP_BLIP_FROM_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C16290",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04C16290 is an empty no-op stub (ScriptLock acquire/release only, 2/0 cells); shared.cs:840039 & 1341358 pass Ped before PED::DELETE_PED; sits in REMOVE_ALL_STICKY_BOMBS_FROM_ENTITY..REMOVE_PICKUP matching GTA5 REMOVE_COP_BLIP_FROM_PED(Ped), kept underscored as stub."
}
```
