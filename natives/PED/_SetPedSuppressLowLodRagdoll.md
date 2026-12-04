---
ns: PED
aliases: ["_SET_TASK_FOLLOW_TARGET_FLAG"]
confidence: verified-descriptive
---
## _SET_PED_SUPPRESS_LOW_LOD_RAGDOLL

```c
// 0x295DD86469A6A4C9
void _SET_PED_SUPPRESS_LOW_LOD_RAGDOLL(Ped ped, BOOL toggle);
```

Sets a per-ped flag that asks the game to suppress the low level-of-detail ragdoll for that ped. The flag is stored and read back as set, and the game's effect was not observed.

### Behavior

The argument is written as a byte in the ped's AI data, and a second byte next to it is cleared by every call. A ped starts with the flag clear. `true` sets the flag, `false` clears it, and the value stays as set (it was still set one second later).

The name suggests the ped keeps its full ragdoll instead of a simplified one when it is far from the camera; this was not observed. The only script that uses it sets it to `true` right after sending a ped walking to a prop it will carry, and to `false` when the scene is torn down.

A ped without AI data is ignored: the player has none, so calling it on the player does nothing. A ped that does not exist is ignored too.

## Parameters
* **ped**: The ped whose low level-of-detail ragdoll is suppressed. The player is ignored.
* **toggle**: true suppresses the low level-of-detail ragdoll, false stops suppressing it.

## Examples
Suppress the low level-of-detail ragdoll of a nearby ped for a second

```lua
local nearby = GetPedNearbyPeds(PlayerPedId(), nil, 0)
local count, first, size = Memory.ReadScriptArray(nearby:ReadInt64(0))
local ped = Memory.ReadEntity(first)
SetPedSuppressLowLodRagdoll(ped, true)
Wait(1000)
SetPedSuppressLowLodRagdoll(ped, false)
```

## Research
```json
{
 "rva": "0x04BDBA80",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "estimate": "PED::_SET_PED_SUPPRESS_LOW_LOD_RAGDOLL",
 "estimate_confidence": "low",
 "estimate_evidence": "FUN_144bdf340: ped component 5 (FUN_144fab120) +0x12d = value, +0x12e = 0. Set to 1 right after TASK_GO_TO_ENTITY on a tagged ped and to 0 at setup; meaning unconfirmed."
}
```
