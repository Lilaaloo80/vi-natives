---
ns: PED
confidence: verified-medium
---
## _SET_OUTFIT_DIRT_LEVEL

```c
// 0x93CA7214A2F6FBF2
void _SET_OUTFIT_DIRT_LEVEL(Ped ped, float level);
```

Stores a dirt amount from 0 to 1 in a ped's outfit data; values outside that range are clamped.

A value below 0 is stored as 0 and a value above 1 as 1. The amount stays set until something changes it (it was unchanged after one second).

Game scripts call it with 0 after washing a character and with 0.5 when waking up in a motel, together with the two neighbouring natives that set the outfit's other grooming levels (`_SET_OUTFIT_WETNESS_LEVEL` and an unnamed float setter).

### Notes

`_GET_PED_DIRT_LEVEL` does not follow this value: it reads different data of the ped (the dirt shader value and the damage decals), and it stayed at 0 while this native was set to 1. No change was visible on screen on Lucia, so the amount is best treated as stored state that other game systems may read.

## Parameters
* **ped**: The ped whose outfit dirt amount is set.
* **level**: Dirt amount, 0.0 (clean) to 1.0 (fully dirty). Values outside the range are clamped.

## Examples
Make the outfit half dirty, then clean it again

```lua
local ped = PlayerPedId()
SetOutfitDirtLevel(ped, 0.5)
Wait(1000)
SetOutfitDirtLevel(ped, 0.0)
```

## Research
```json
{
 "rva": "0x04BD7530",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: clamp(v,0,1) to +0x97c of the appearance comp; _SET_PED_HAIR_WETNESS's blend uses +0x97c as floor while it decays. Wake-up sets 0.5 with 0x10128/FD9C/F035; washing sets 0. Exec order forces SetM..SetOutfitW."
}
```
