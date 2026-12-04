---
ns: PED
aliases: ["_SET_DAMAGE_TYPE_ENABLED_FOR_PED", "_SET_DAMAGE_TYPE_OFFENSE_ENABLED"]
confidence: rage.tools r1-medium
---
## _SET_DAMAGE_TYPE_ENABLED_FOR_ATTACKER

```c
// 0x2C5522121E4C41F8
void _SET_DAMAGE_TYPE_ENABLED_FOR_ATTACKER(Ped p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BD61E0",
 "calls": 9,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(ped,type<19,bool) sets bit0 of +0xe8+type*0xc; 0xE257 DEFENSE_ENABLED sets bit1, 0xBB57 IMMUNITY bit2. OFFENSE sorted after IMMUNITY, breaking E257<x<BB57; attacker-side noun kept (earlier reading: bit0 read on attacker)."
}
```
