---
ns: PED
aliases: ["_IS_PED_REACTING"]
confidence: rage.tools estimate low
---
## _IS_PED_READY_FOR_AMBIENT_TASK

```c
// 0xE635BEA1F614CD7F
BOOL _IS_PED_READY_FOR_AMBIENT_TASK(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD1470",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: false when ragdoll component busy, IS_STUNT_JUMP_IN_PROGRESS, flag +0xe40 bit5, a task slot type 2 or a stopped test; else true. Heist script waits for it with !IS_PED_IN_MELEE_COMBAT before _HALT_INTERACTION."
}
```
