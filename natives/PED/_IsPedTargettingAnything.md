---
ns: PED
aliases: ["_IS_PED_TALKING"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_PED_TARGETTING_ANYTHING

```c
// 0x15E6BC7F1F299128
BOOL _IS_PED_TARGETTING_ANYTHING(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD1B30",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Player: player info +0x10c8 target handle (+0xfc0, state +0x1010 1/2/3) valid; AI: aiming check plus task slot 0x12 target, through callees shared only with _IS_PED_TARGETTING_ENTITY. Script tests PLAYER_PED_ID when player control on."
}
```
