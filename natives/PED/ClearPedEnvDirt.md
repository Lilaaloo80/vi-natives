---
ns: PED
confidence: corroborated
---
## CLEAR_PED_ENV_DIRT

```c
// 0x597BAD5A9A7A26AA
void CLEAR_PED_ENV_DIRT(Ped ped);
```

Removes the environmental dirt from a ped, the dirt picked up from the world, so that the ped reads as clean again.

### Usage
Scripts call it when they reset a ped between scenes, together with `ClearPedBloodDamage` and `ClearPedWetness`, and sometimes with `ClearPedDecorations` and `ClearPedDamageDecalByZone`.

### Behaviour
The handler takes only the ped and returns nothing; it does nothing for a null ped. It has no zone argument: use `ClearPedDamageDecalByZone` for decals. Running the whole cleaning set above on a ped dirtied by `ApplyPedDamagePack` brought `_GetPedDirtLevel` back to 0, but this native alone was not measured.

## Parameters
* **ped**: The ped to clean.

## Examples
Reset a ped to a clean state

```lua
local ped = PlayerPedId()
ClearPedBloodDamage(ped)
ClearPedWetness(ped)
ClearPedEnvDirt(ped)
```

## Research
```json
{
 "rva": "0x04BC7E70",
 "calls": 69,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x6585D955A68452A5 (CLEAR_PED_ENV_DIRT)"
}
```
