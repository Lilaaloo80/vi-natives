---
ns: PED
confidence: verified-high
---
## CLEAR_PED_BLOOD_DAMAGE

```c
// 0x5A5BA7E8701DD98A
void CLEAR_PED_BLOOD_DAMAGE(Ped ped);
```

Removes the blood from a ped: the blood on its body disappears and the ped stops counting as bloody.

### Effect

On a ped with blood on its skin (Lucia, after a damage pack that smears blood on the hands), one call makes `_IS_BLOODY` return false and the blood is gone from the hands on screen a second later. The ped's dirt level, read with `_GET_PED_DIRT_LEVEL`, went from 1.0 to 0.0 at the same time, so that level includes the damage-pack blood.

### Usage in game scripts

Scripts call it next to `CLEAR_PED_WETNESS` and `CLEAR_PED_ENV_DIRT` (and sometimes `_CLEAR_PED_SWEAT` and `CLEAR_PED_DECORATIONS`) when they reset a ped, for example after restoring its health. `CLEAR_PED_BLOOD_DAMAGE_BY_ZONE` is the variant that takes a single zone.

## Parameters
* **ped**: The ped to clean.

## Examples
Wash the blood off the player

```lua
local ped = PlayerPedId()
if (IsBloody(ped)) then
    ClearPedBloodDamage(ped)
end
```

## Research
```json
{
 "rva": "0x04BC7CA0",
 "calls": 94,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x8FE22675A5A45817 (CLEAR_PED_BLOOD_DAMAGE)"
}
```
