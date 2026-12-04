---
ns: PED
aliases: ["_HAS_PED_ACTIVE_STATE", "_HAS_STOPPED_LIVING"]
confidence: rage.tools estimate low
---
## _HAS_STARTED_WEAPON_ACTION

```c
// 0xB178F8B7600A064D
BOOL _HAS_STARTED_WEAPON_ACTION(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BFA80",
 "calls": 561,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped targeting comp (slot 0x40, holds driveby weapons) +0x128 != 1; not death: scripts test (IS_PED_RELOADING || this) && !IS_PED_DEAD_OR_DYING, and !RELOADING && !this before scenarios; 561 calls; noun guessed"
}
```
