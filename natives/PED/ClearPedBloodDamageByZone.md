---
ns: PED
confidence: corroborated
---
## CLEAR_PED_BLOOD_DAMAGE_BY_ZONE

```c
// 0xABF7260BA91C4873
void CLEAR_PED_BLOOD_DAMAGE_BY_ZONE(Ped ped, int zone);
```

Removes the blood damage drawn on one body zone of a ped. Scripts always pass zone 17.

### Usage
The only callers reset a ped after a scripted fight and always pass `17`, the same value they pass to `ClearPedDamageDecalByZone` and `ClearPedWearDecalsByZone` when cleaning a ped completely. It is therefore most likely the whole-body zone, but the other zone numbers are never passed by the scripts and are unmapped.

### Behaviour
The handler does nothing when the ped is null or has no damage data, and it returns nothing. Scripts that fully clean a ped also call `ClearPedBloodDamage` and `ClearPedDamageDecalByZone`.

## Parameters
* **ped**: The ped to clean.
* **zone**: The body zone to clear. Scripts pass 17, most likely the whole body.

## Examples
Wash the blood off a ped

```lua
local ped = PlayerPedId()
ClearPedBloodDamageByZone(ped, 17)
ClearPedBloodDamage(ped)
```

## Research
```json
{
 "rva": "0x04BC7C20",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x56E3B78C5408D9F4 (CLEAR_PED_BLOOD_DAMAGE_BY_ZONE)"
}
```
