---
ns: PED
aliases: ["VI_GET_PED_VITAL"]
confidence: verified-descriptive
---
## _GET_PED_ARMOUR_ON_BODY_PART

```c
// 0x8A0D044446E8FB87
float _GET_PED_ARMOUR_ON_BODY_PART(Ped ped, int bodyPart);
```

Returns the armour a ped has on one body part, or -1.0 when that part carries no armour piece.

Armour is tracked per body part. Scripts use these indexes:

| Index | Body part |
| --- | --- |
| 0 | Head |
| 1 | Torso |
| 2 | Left arm |
| 3 | Right arm |
| 4 | Left leg |
| 5 | Right leg |

An index above 5 gives -1.0, like a part without armour. Do not pass a negative index.

### Notes
- A ped that wears no armour (the player without a protective outfit, the player's partner) gives -1.0 for all six parts, while `_GET_PED_TOTAL_ARMOUR` gives 0.
- -1.0 means there is no armour piece on that part, which is different from a piece whose value has dropped to 0.0.
- The value is read from the piece itself. A script that takes damage on a part reads it, subtracts the damage, clamps at 0 and writes it back with `_FORCE_SET_PED_ARMOUR_ON_BODY_PART`; that setter does nothing on a part that has no armour piece.
- Tested in the game (build 1.0.2.1): the player without an armour piece gave -1.0 for all six parts. With a Body Armor kit worn, the type set with `_SET_PED_ARMOUR_TYPE` and a refill, the torso gave 20.0 for `light_armour` and 150.0 for `standard_player_armour`. The other five parts gave -1.0.

## Parameters
* **ped**: The ped whose armour is read.
* **bodyPart**: Body part index: 0 head, 1 torso, 2 left arm, 3 right arm, 4 left leg, 5 right leg.

## Return value
The armour value of the part, or -1.0 when there is no armour piece on it.

## Examples
List the armour on each body part

```lua
local ped = PlayerPedId()
local parts = { 'head', 'torso', 'left arm', 'right arm', 'left leg', 'right leg' }
local missing = 0
for index, name in ipairs(parts) do
    local armour = GetPedArmourOnBodyPart(ped, index - 1)
    if armour < 0 then
        missing = missing + 1
        print(name .. ': no armour piece')
    else
        print(('%s: %.1f'):format(name, armour))
    end
end
```

## Research
```json
{
 "rva": "0x04BCB960",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(ped, part) -> float: FUN_142b84b60(ped, part) record, returns +0 when an item is at +0x10, else -1; script maps hashes head/LeftArm/RightArm/leftleg/rightleg to 0,2..5 (torso 1), subtracts damage and writes back with 0xD407; GTA V GET_PED_ARMOUR takes no part"
}
```
