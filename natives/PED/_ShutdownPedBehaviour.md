---
ns: PED
aliases: ["_SHUTDOWN_PED_ACTIVE_INTERACTION", "_SET_PED_INTERACTION_ABORTED"]
confidence: rage.tools iter1-medium
---
## _SHUTDOWN_PED_BEHAVIOUR

```c
// 0xD26887942AEDDDC6
void _SHUTDOWN_PED_BEHAVIOUR(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C16BE0",
 "calls": 111,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C16BE0->143c23290 gets ped behaviour comp (144f013e0), frees active 0x1350-byte behaviour at +0x110 via 14099eae0/145436b30/144d9c130, updates cooldowns and clears +0x540/+0x5a0 bit 10; 111 calls before CLEAR_PED_TASKS; not SPAWNPOINTS_GET_SEARCH_RESULT_FLAGS."
}
```
