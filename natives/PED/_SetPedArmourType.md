---
ns: PED
aliases: ["SET_PED_ALERTNESS"]
confidence: verified-descriptive
---
## _SET_PED_ARMOUR_TYPE

```c
// 0x3A50383585BB93AA
void _SET_PED_ARMOUR_TYPE(Ped ped, Hash armourType);
```

Sets the armour type of a ped. The type sets the maximum armour of every body part that carries an armour piece. It does not set an alertness level.

The handler (0x144BD7960) calls 0x144BE2560. That function stores the hash at +0x25C of ped component 0x15, then applies it. It creates the component when the ped has none.

### Armour types
Shipped scripts pass these hashes:

| Hash | Name |
| --- | --- |
| 0xA15C4005 | `standard_player_armour` |
| 0x8DAD60D8 | `standard_armour` |
| 0xF782CD04 | `light_armour` |
| 0x4F9FEE97 | not named |
| 0x1061FA45 | not named |

0xA15C4005 is the most common one.

### How scripts use it
Scripts set the type, then fill all six body parts with `_SET_PED_ARMOUR_ZONE_HEALTH(ped, _GET_PED_MAX_ARMOUR_ON_BODY_PART(ped, part), part)`.

### A ped needs an armour piece
The type alone gives no armour. A body part has an armour record only while the ped wears an armour piece on it. The game mode scripts test for a worn vest with `_IS_PED_WEARING_ITEM_WITH_TAG(ped, joaat('pedappearance'), joaat('tactical_armortorso'))`.

### Tested in the game
Build 1.0.2.1, on the player.

- Without an armour piece the call changes nothing the armour getters show. All six parts read -1.0 before and after.
- With a Body Armor kit worn (kit 0x2A434C52), `light_armour` gives the torso a maximum of 20.0 and `standard_player_armour` gives it 150.0. The other five parts stay at -1.0.

## Parameters
* **ped**: The ped.
* **armourType**: Hash of the armour type name, for example joaat('light_armour').

## Examples
Give a ped that wears a vest light armour and fill it

```lua
local ped = PlayerPedId()
SetPedArmourType(ped, 0xF782CD04)
for part = 0, 5 do
    local max = GetPedMaxArmourOnBodyPart(ped, part)
    if max > 0.0 then
        SetPedArmourZoneHealth(ped, max, part)
    end
end
```

## Research
```json
{
 "rva": "0x04BD7960",
 "calls": 21,
 "arg_cells": 3,
 "return_cells": 0
}
```
