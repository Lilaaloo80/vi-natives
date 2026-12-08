---
ns: PED
aliases: ["VI_SET_PED_VITAL"]
confidence: rage.tools exe-ghidra-consensus
---
## _SET_PED_ARMOUR_ZONE_HEALTH

```c
// 0xC3357AF4A6E5DEC9
void _SET_PED_ARMOUR_ZONE_HEALTH(Ped ped, float value, int bodyPart);
```

Sets the armour of one body part of a ped.

Scripts use it to refill armour. They set the armour type with `_SET_PED_ARMOUR_TYPE`, then call this for parts 0 to 5 with `_GET_PED_MAX_ARMOUR_ON_BODY_PART(ped, part)` as the value.

A part has an armour record only while the ped wears an armour piece on it. See `_SET_PED_ARMOUR_TYPE`.

## Parameters
* **ped**: The ped.
* **value**: The armour value to set.
* **bodyPart**: Body part index: 0 head, 1 torso, 2 left arm, 3 right arm, 4 left leg, 5 right leg.

## Research
```json
{
 "rva": "0x04BD79E0",
 "calls": 79,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(ped,float,index): FUN_144be2480 clamps the value against the per-index record (indices 0..5) of the incapacitation component, or applies damage when it falls to 0; scripts refill every index 0..5 with its max right after SET_PED_ALERTNESS(armour hash). Shares callees with SET_PED_ALERTNESS. | blind second reading: _SET_PED_ARMOR_ZONE_HEALTH"
}
```
