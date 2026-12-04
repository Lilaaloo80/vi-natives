---
ns: PED
aliases: ["_SET_PED_PROPELLED_FROM_VEHICLE"]
confidence: verified-descriptive
---
## _SET_PED_RAGDOLL_ON_COLLISION

```c
// 0x12D28EC456982957
void _SET_PED_RAGDOLL_ON_COLLISION(Ped ped, BOOL toggle);
```

Turns on or off a per-ped flag that lets the ped fall into ragdoll when it collides with something. Passing false sets the flag that disables it, true clears it again.

### Behavior

The native flips a single bit in a block of per-ped flags and leaves the other bits alone. A new ped, the player included, has the bit clear: ragdoll on collision is on by default. `false` sets the bit and `true` clears it, and the value stays until the next call, even after waiting several seconds.

The effect on the ped's behavior in a collision was not measured. Mission scripts use it in two ways: a ped that must never fall (a kidnapped ped given `SetPedCanRagdoll(ped, false)` and `SetPedCanRagdollFromPlayerImpact(ped, false)`) also gets `false`; a script that has just hit a ped with a vehicle and applied a damage pack calls it with `true` on that ped.

A ped that does not exist is ignored.

## Parameters
* **ped**: The ped whose collision ragdoll flag is set.
* **toggle**: true lets the ped ragdoll on collision (the default), false stops it.

## Examples
Stop the player from ragdolling on collisions for a few seconds

```lua
local ped = PlayerPedId()
SetPedRagdollOnCollision(ped, false)
Wait(5000)
SetPedRagdollOnCollision(ped, true)
```

## Research
```json
{
 "rva": "0x04BDA460",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Ped component 0x49 +0x10 bit 1 = !toggle. Scripts pass 0 right after SET_PED_CAN_RAGDOLL(0)/SET_PED_CAN_RAGDOLL_FROM_PLAYER_IMPACT(0), and 1 on a ped hit by a vehicle; official name and (Ped, BOOL) fit. | blind second reading: SET_PED_RAGDOLL_ON_COLLISION"
}
```
