---
ns: PED
aliases: ["IS_CONVERSATION_PED_DEAD", "_IS_COVERED_IN_BLOOD"]
confidence: verified-descriptive
---
## _IS_DIRTY

```c
// 0x97604F3347D5F23A
BOOL _IS_DIRTY(Ped ped);
```

Returns true when the ped carries enough of the dirt marks the game counts as dirty. It is false for an ordinary ped, and it is not driven by the ped's dirt level or by the blood and mud of damage packs.

### How it is computed

The game counts the decals on the ped that belong to three classes, then adds the counts with weights and compares the sum with a threshold. In a running game the weights read from memory were 5, 8 and 20 for the three classes, and the threshold 20: one decal of the heaviest class, or three of the middle one, or four of the lightest, is enough. The ped's dirt level plays no part.

### What does not make it true

It stayed false for the player (whose dirt level read 1.0) and for the partner ped through each of these `ApplyPedDamagePack` calls, each followed by `ClearPedBloodDamage`, `ClearPedWearDecalsByZone` and `ClearPedDamageDecalByZone`:

| Pack | `IsBloody` | `IsMuddyPed` | `IsDirty` |
| --- | --- | --- | --- |
| 0x8974AC5B | false | false | false |
| 0x34299488 | true | false | false |
| 0xECDB5427 | true | false | false |
| 0xBD2F3424 | false | true | false |
| 0x44FEF28F | false | false | false |
| 0xD7D636E5 | true | false | false |
| 0x2222B503 | true | false | false |
| 0xE6F0A468 | false | false | false |

So the three natives count different decal classes: blood packs raise `IsBloody`, the mud pack raises `IsMuddyPed`, and the decals `IsDirty` counts come from something else that none of these packs produced.

### How scripts use it

Scripts combine it with `IsBloody`, `IsMuddyPed` and the wetness of the ped to decide whether the player looks presentable: a gate returns early when any of them is true, a conversation comment about the player's appearance is allowed when one of them is true, and some checks run it on the partner character too.

It takes one ped and resolves it to its engine object; a null or unknown ped gives false.

## Parameters
* **ped**: The ped to test, for example the player ped or the partner ped.

## Return value
true when the weighted count of the ped's dirt decals reaches the threshold, false otherwise (also for a ped that does not resolve).

## Examples
Tell whether the player looks too dirty

```lua
local ped = PlayerPedId()
if IsDirty(ped) then
    print('The player is too dirty')
else
    print('The player is presentable')
end
```

## Research
```json
{
 "rva": "0x04BCF6C0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "PED::_IS_DIRTY",
 "estimate_confidence": "low",
 "estimate_evidence": "ped -> weighted count of ped decals kinds 0x10010/0x10020/0x10040 >= DAT_14aaf40d4; discoverables ORs it with 0xE63EAC6E775AA9B4 and 0x20FE5344A5BD5052 for an appearance comment; which dirt kind is a guess",
 "scripthook_vi_guess": "IS_CONVERSATION_PED_DEAD",
 "scripthook_vi_confidence": "inferred-medium"
}
```
