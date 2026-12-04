---
ns: PED
aliases: ["GET_PED_DIRT_LEVEL"]
confidence: verified-medium
---
## _GET_PED_DIRT_LEVEL

```c
// 0xE9FD50E9639E69CC
float _GET_PED_DIRT_LEVEL(Ped ped);
```

Returns how dirty a ped is as a float from 0 (clean) upward; fully dirty gives about 1.0, and the value can exceed 1.0 when the character's persistent dirt adds to it.

The value is the sum of two terms, each limited to 1.0: the dirt picked up from the environment (mud, blood and dust applied to the ped's skin and clothes) and a term based on the dirt of the persistent character (one tenth of a counter). The result therefore stays between 0 and 2.

### Notes
- Scripts compare it with 0.5 to decide whether the ped counts as dirty (for example the player in a conversation, or a ped whose blackboard flag for being dirty is set when the level is 0.5 or more).
- `APPLY_PED_DAMAGE_PACK` raises it: in a test, the pack `0xFA2CAD42` with damage 1.0 and multiplier 1.0 took a clean player to 1.0. The same pack with damage 0.5 and the pack `0x4FD8E7BF` with damage 0.0 changed nothing in one test, so the damage argument matters.
- It is lowered by `CLEAR_PED_ENV_DIRT`, `CLEAR_PED_BLOOD_DAMAGE` and `_CLEAR_PED_WEAR_DECALS_BY_ZONE(ped, 17)`. `CLEAR_PED_ENV_DIRT` alone removed only the environment term in one test: a part of the level stayed until the other two calls ran.
- Resetting a dirt zone of the persistent character (`_RESET_SPECIFIC_PERSCHAR_DIRT_ZONE_BY_HASH`) also lowers it.
- A value is read live: other scripts that dirty or wash the ped change it between two calls.

## Parameters
* **ped**: The ped whose dirt level is read.

## Return value
The dirt level: 0.0 for a clean ped, about 1.0 for a fully dirty one, up to 2.0.

## Examples
Tell whether a ped looks dirty

```lua
local dirt = GetPedDirtLevel(ped)
print(('Dirt level %.2f'):format(dirt))
if dirt > 0.5 then
    print('The ped looks dirty')
end
```

Make a ped dirty and then wash it

```lua
ApplyPedDamagePack(ped, 0xFA2CAD42, 1.0, 1.0)
Wait(250)
local dirty = GetPedDirtLevel(ped)
print(('After the damage pack: %.2f'):format(dirty))

ClearPedEnvDirt(ped)
ClearPedBloodDamage(ped)
ClearPedWearDecalsByZone(ped, 17)
Wait(300)
local washed = GetPedDirtLevel(ped)
print(('After washing: %.2f'):format(washed))
```

## Research
```json
{
 "rva": "0x04BCC4C0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Sums clamp(component +0x154,0..1) and 0.1*int +0x1414 of the dirt/sweat/wetness component (shared with CLEAR_PED_ENV_DIRT, _SET_PERSCHAR_DIRT_INTENSITY); scripts test the player's value > 0.5 next to _GET_PED_WETNESS_AMOUNT.",
 "estimate": "PED::GET_PED_DIRT_LEVEL",
 "estimate_confidence": "low",
 "estimate_evidence": "list-signature,confidence:low: ped -> float: comp FUN_144e726b0, FUN_142969520(+8, index +0x154); a club conversation tests the player <= 0.5; RDR2 name, untaken, sorts _GET_PED_DESIRED_HEADING < it < _GET_PED_DRUNK_LEVEL; dirt is unproven"
}
```
