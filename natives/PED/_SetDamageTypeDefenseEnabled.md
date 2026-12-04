---
ns: PED
aliases: ["_SET_DAMAGE_TYPE_IMMUNITY"]
confidence: rage.tools estimate low
---
## _SET_DAMAGE_TYPE_DEFENSE_ENABLED

```c
// 0xE25769A7AD5DB275
void _SET_DAMAGE_TYPE_DEFENSE_ENABLED(Ped p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BD6160",
 "calls": 41,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: damage-modifier record (144bdd5b0) per-damage-type byte +0xE8+type*0xC (type<19) bit1 = toggle, read on the hit ped; bit0 is 0x2C55, bit2 immunity (0xBB57). Scripts pair it with _SET_DAMAGE_MODIFIER_FOR_DAMAGE_TYPE. Sorts before 0x2C55/0xBB57."
}
```
