---
ns: ENTITY
aliases: ["_IS_ENTITY_IN_RAGDOLL"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_ENTITY_IN_WATER_PHYSICALLY

```c
// 0xB7CABC5805CB43F8
BOOL _IS_ENTITY_IN_WATER_PHYSICALLY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0E040",
 "calls": 15,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(entity) -> the same function IS_ENTITY_IN_WATER uses (145b77fe0) with flag 0: skips the ped +0x222 shortcut and checks swim flags/physics in-water byte +0x10. Scripts test it on knocked-out peds and the player. Sorts before IS_ENTITY_IN_WATER (prefix rule)."
}
```
