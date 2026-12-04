---
ns: PED
aliases: ["SET_MISSION_PED_STATE"]
confidence: verified-medium
---
## _SET_MISSION_ENTITY_DIRT_LEVEL

```c
// 0xE87223F8BC3B8547
BOOL _SET_MISSION_ENTITY_DIRT_LEVEL(Ped ped, int zone, int level);
```

Sets the dirt scalar of a ped's body shader from a built-in table of preset levels, and returns whether the zone and level pair was found in that table.

### How it works

The game computes `zone * 12 + level` and looks it up in a table of 11 float entries. When the pair is listed, the float is written to the ped's shader component (offset `+0x30`) and the native returns `true`. When the pair is not listed, the zone is not below 8, or the level is not below 12, nothing is written and it returns `false`.

Two tables exist; the ped picks one with a flag bit (the player uses the first). Pairs found in the first table:

| zone | level | value |
| --- | --- | --- |
| 3 | 9 | 0.669 |
| 4 | 8 | 0.820 |
| 5 | 4 | 0.942 |
| 5 | 6 | 0.971 |
| 5 | 8 | 1.000 |
| 5 | 10 | 1.029 |
| 6 | 0 | 1.058 |
| 6 | 2 | 1.087 |
| 6 | 4 | 1.116 |
| 6 | 6 | 1.145 |
| 6 | 8 | 1.174 |

The second table lists the same pairs with values from 0.632 to 1.110 (1.000 at zone 6, level 0).

### Notes

- The written value stays until something else rewrites it; it is not reset on its own.
- It is a shader scalar: `GetPedDirtLevel` does not follow it, and no visible change on the player was captured.
- Zone 0 to 2 and any level not in the table return `false`, so most arguments do nothing.

## Parameters
* **ped**: The ped whose body shader receives the dirt value.
* **zone**: Body zone index, 0 to 7. Only zones 3 to 6 have entries.
* **level**: Dirt level within the zone, 0 to 11. Only some levels of each zone have entries.

## Return value
true when the zone and level pair has an entry and its value was written, false otherwise.

## Examples
Apply a preset dirt level to a ped

```lua
local ped = PlayerPedId()
local applied = SetMissionEntityDirtLevel(ped, 5, 6)
print(applied)
```

## Research
```json
{
 "rva": "0x03E90D20",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "estimate": "PED::_SET_MISSION_ENTITY_DIRT_LEVEL",
 "estimate_confidence": "low",
 "estimate_evidence": "needs zone < 8 and level < 12; looks the float for zone*12+level up in the table the PERSCHAR dirt natives use (per ped +0x294 bit 2) and writes it to the ped shader component +0x30; true when found; native.cs wrapper only"
}
```
