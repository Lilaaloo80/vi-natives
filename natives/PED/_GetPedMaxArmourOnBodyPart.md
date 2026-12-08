---
ns: PED
aliases: ["VI_GET_PED_VITAL_MAX", "GET_PED_LASSO_HOGTIE_FLAG"]
confidence: verified-medium
---
## _GET_PED_MAX_ARMOUR_ON_BODY_PART

```c
// 0x9B2B5774602469A3
float _GET_PED_MAX_ARMOUR_ON_BODY_PART(Ped ped, int bodyPart);
```

Returns the most armour one body part of a ped can hold, or -1.0 when that part carries no armour piece.

The maximum comes from the ped's armour type, set with `_SET_PED_ARMOUR_TYPE`. Scripts refill a part with `_SET_PED_ARMOUR_ZONE_HEALTH(ped, _GET_PED_MAX_ARMOUR_ON_BODY_PART(ped, part), part)`.

### Tested in the game
Build 1.0.2.1, on the player.

- Without an armour piece all six parts give -1.0.
- With a Body Armor kit worn, the torso (part 1) gives 20.0 for the type `light_armour` and 150.0 for `standard_player_armour`. The other five parts give -1.0.

## Parameters
* **ped**: The ped whose armour is read.
* **bodyPart**: Body part index: 0 head, 1 torso, 2 left arm, 3 right arm, 4 left leg, 5 right leg.

## Return value
The maximum armour of the part, or -1.0 when there is no armour piece on it.

## Research
```json
{
 "rva": "0x04BCD1B0",
 "calls": 82,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Demoted: (ped,part 0-5)->float from armour record 0x142b84b60 (+4, default const), not a lasso BOOL. Scripts refill with _SET_PED_ARMOUR_ZONE_HEALTH(ped, this(ped,i), i) and test armour-on-part >= it. Fits KNOWN_LOOT_TABLES<x<MAX_BASE_HEALTH."
}
```
