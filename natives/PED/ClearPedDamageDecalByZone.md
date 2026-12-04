---
ns: PED
confidence: corroborated
---
## CLEAR_PED_DAMAGE_DECAL_BY_ZONE

```c
// 0x1033B5D5ADC38651
void CLEAR_PED_DAMAGE_DECAL_BY_ZONE(Ped ped, int zone, int decalType);
```

Removes the damage decals of a given kind from one body zone of a ped. Scripts pass zone 17 and the hash "All" to remove them everywhere.

### Usage
It is called when a ped is reset after a fight or a scene, usually next to `ClearPedBloodDamage`, `ClearPedWetness` and `ClearPedEnvDirt`. Almost every call is `(ped, 17, "All")`. One script clears the player's zones 1, 5 and 8 individually with `"All"`, so the zone numbers are body parts and 17 is most likely the whole body; the individual zones are not mapped.

### Behaviour
The handler does nothing when the ped is null or has no damage data, and it returns nothing. The decal hash selects which kind of decal goes away; `Hash("All")` is the only value seen in nearly every call, and a few calls pass a variable instead.

## Parameters
* **ped**: The ped to clean.
* **zone**: The body zone to clear. Scripts pass 17, most likely the whole body.
* **decalType**: Hash of the decal kind to remove. Scripts pass the hash of "All".

## Examples
Remove every damage decal from the player

```lua
local ped = PlayerPedId()
ClearPedDamageDecalByZone(ped, 17, 'All')
```

## Research
```json
{
 "rva": "0x04BC7D10",
 "calls": 49,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x523C79AEEFCC4A2A (CLEAR_PED_DAMAGE_DECAL_BY_ZONE)"
}
```
