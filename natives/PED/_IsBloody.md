---
ns: PED
aliases: ["_IS_ANIMAL_SKINNED"]
confidence: verified-medium
---
## _IS_BLOODY

```c
// 0xE63EAC6E775AA9B4
BOOL _IS_BLOODY(Ped ped);
```

Returns true when a ped is covered in enough blood to count as bloody, false otherwise.

### What makes a ped bloody

Blood applied by `APPLY_PED_DAMAGE_PACK` is the usual source. In a test, damage pack `0xFA2CAD42` (applied with `0.0, 1.0`) made the player bloody, while damage pack `0x4FD8E7BF` left the player not bloody even though it dirtied them (`_GET_PED_DIRT_LEVEL` 0.6). The check weighs the ped's blood decals against a threshold, so a light amount of blood or plain dirt does not trigger it.

### Clearing it

`CLEAR_PED_BLOOD_DAMAGE` is what turns the result back to false: with the blood pack applied, `CLEAR_PED_ENV_DIRT` alone left it true, then `CLEAR_PED_BLOOD_DAMAGE` made it false.

### Usage in game scripts

Scripts call it on the player ped (23 of 29 calls) to pick a reaction line or a dialogue variant, alongside wetness and drunkenness checks.

## Parameters
* **ped**: The ped to check.

## Return value
true if the ped has enough blood on the body to count as bloody, false otherwise.

## Examples
Wash the player when blood is detected

```lua
local ped = PlayerPedId()
ApplyPedDamagePack(ped, 0xFA2CAD42, 0.0, 1.0)
Wait(300)
if IsBloody(ped) then
    print('The player is covered in blood, washing')
    ClearPedBloodDamage(ped)
end
```

## Research
```json
{
 "rva": "0x04BCF4C0",
 "calls": 29,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Weighted count of ped damage decals kinds 0x12/0x22/0x42 >= threshold 14aaf40b4; exact triplet sibling of _IS_DIRTY (0x10..0x40) and _IS_MUDDY_PED (0x14..0x44); scripts pick dialogue on the player. Window IS_ANY_HOSTILE_PED_NEAR_POINT<X<IS_CONTROL_JUST_PRESSED [RDR2 same native: _IS_ANIMAL_SKINNED] [RDR2 same native: _"
}
```
