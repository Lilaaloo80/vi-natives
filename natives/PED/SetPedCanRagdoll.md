---
ns: PED
confidence: verified-high
---
## SET_PED_CAN_RAGDOLL

```c
// 0xA95AB1D54ED7C88F
void SET_PED_CAN_RAGDOLL(Ped ped, BOOL toggle);
```

Allows or forbids a ped from going into ragdoll. With false the ped stays on its feet even when a ragdoll is requested or it is hit; true gives the default ragdoll behaviour back.

### Behaviour

The native stores a ragdoll mode in the low four bits of a flags field of the ped's engine data. A ped that can ragdoll has mode 2 (the player starts there); `false` sets it to 0, and when the ped was in an active ragdoll mode the game also cancels the ongoing ragdoll behaviour first. `true` only writes the default mode 2 when the ped is at 0; any other non-zero mode is left alone.

With `false`, a ragdoll request made by script (for example the natural-motion request used for explosions) still reports success, but the ped does not enter ragdoll: `IsPedRagdoll` stays false.

The setting is per ped and has no getter. A script that needs to give the ped back its previous state must remember what it set. Scripts of the game pair it with `SetRagdollBlockingFlags` and `SetPedCanRagdollFromPlayerImpact`, and most often call it with `true` right after a ped is created or revived, and with `false` for scripted allies and during animations that must not be interrupted.

## Parameters
* **ped**: The ped to change.
* **toggle**: false forbids ragdoll for this ped; true allows it again.

## Examples
Keep the player on their feet

```lua
local ped = PlayerPedId()
SetPedCanRagdoll(ped, false)
```

## Research
```json
{
 "rva": "0x04BD83B0",
 "calls": 688,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xB128377056A54E2A (SET_PED_CAN_RAGDOLL)"
}
```
