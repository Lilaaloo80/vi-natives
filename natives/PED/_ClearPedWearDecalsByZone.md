---
ns: PED
aliases: ["_CLEAR_PED_WEAR_AND_TEAR_BY_ZONE"]
confidence: rage.tools estimate low
---
## _CLEAR_PED_WEAR_DECALS_BY_ZONE

```c
// 0xFDF5C2281251A7EC
void _CLEAR_PED_WEAR_DECALS_BY_ZONE(Ped ped, int zone);
```

Clears the wear decals of a ped in one body zone, given as a zone index. Scripts call it on the player ped with zones 17, 5 and 8.

### Behaviour
The native looks up the ped's decal data and asks the decal system to clear every decal of the 'ALL' type in the given zone, with a fade value of -1.0.

### Zones
The zone is a body-zone index. Scripts pass 17 when they reset the player's look (together with `ClearPedBloodDamage` and `ClearPedEnvDirt`), and 5 and 8 when they change the player's outfit. The meaning of each index is not named in the scripts.

### Limits
Calling it with zones 17, 5 and 8 on the player does not fault and returns nothing. It does not remove the blood left by a damage pack and does not change the dirt level read by `GetPedDirtLevel`, so it acts on a separate decal layer (wear marks) from the one `ClearPedBloodDamage` clears. No effect on that layer could be observed in the game.

## Parameters
* **ped**: The ped whose wear decals are cleared. Scripts pass the player ped.
* **zone**: Index of the body zone to clear. Scripts use 17, 5 and 8.

## Examples
Reset the player's look

```lua
local ped = PlayerPedId()
ClearPedBloodDamage(ped)
ClearPedEnvDirt(ped)
ClearPedWearDecalsByZone(ped, 17)
```

## Research
```json
{
 "rva": "0x04BC85D0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: same decal clear as _CLEAR_PED_OVERLAY_DAMAGE_BY_ZONE ('All', -1.0) but type mask 1 instead of 4; grooming/outfit scripts call it per zone (5, 8, 17) beside the overlay clear. Sorts _CLEAR_PED_WALK_STYLE < x < CLEAR_PED_WETNESS."
}
```
