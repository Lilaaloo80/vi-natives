---
ns: PED
aliases: ["_REMOVE_PED_ACCESSORIES", "_REMOVE_PED_ALL_WEAPONS"]
confidence: rage.tools estimate low
---
## _REMOVE_PED_ACTIVE_ITEM

```c
// 0x85733301156C236F
void _REMOVE_PED_ACTIVE_ITEM(Ped p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BD4190",
 "calls": 47,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: ped item comp: b1 clears block bit 2 of +0x7c and, if no other block bit, transfers the slot item out (reason 0x518E5C1C); b2 re-equips via the equip request (paths shared with RESURRECT_PED). Scripts (ped,1,1)."
}
```
