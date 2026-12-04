---
ns: PLAYER
aliases: ["_SPECIAL_ABILITY_SET_DISABLED"]
confidence: rage.tools iter1-medium
---
## _SPECIAL_ABILITY_DEACTIVATE

```c
// 0x10FE878A519C8447
void _SPECIAL_ABILITY_DEACTIVATE(Ped p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04509250",
 "calls": 232,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04509250->FUN_14450f690: official GTA5 PLAYER::SPECIAL_ABILITY_DEACTIVATE (+1 BOOL arg); resolves Ped + slot, gets ability slot +0x70+slot*8, calls deactivate vfunc +0x80(slot, flag, 0); 232 calls guarded by IS_SPECIAL_ABILITY_ACTIVE; right after ACTIVATE. [skeptic: Ped(2)+slot+BOOL = 4 cells vs GTA V (Player,Any) = "
}
```
