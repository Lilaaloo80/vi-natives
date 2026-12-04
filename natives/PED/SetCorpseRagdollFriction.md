---
ns: PED
confidence: verified-descriptive
---
## SET_CORPSE_RAGDOLL_FRICTION

```c
// 0x8794E410D8CADCC5
void SET_CORPSE_RAGDOLL_FRICTION(Ped ped, float friction);
```

Sets how much a dead ped's ragdoll body grips the ground; lower values make the corpse slide more, 1.0 is the value scripts use most.

### Behaviour

The native stores the float in the ped's engine data. For a living ped (the player) the value read back correctly in the same tick (default -1.0, then 0.25), and was back to -1.0 on the next frame, so it only matters for a ped that is dead or dying. The physical effect on a corpse was not observed.

Scripts of the game call it with 1.0 (six calls), 0.25 (two) and 0.0 (one), usually right after a ped is killed or placed in a scene; the value 0.0 is used when a ped dies in a scripted area so that the body slides freely.

## Parameters
* **ped**: The ped whose corpse is affected.
* **friction**: Ground friction of the ragdoll body after death. Scripts use 0.0, 0.25 and 1.0.

## Examples
Make a ped slide when it falls

```lua
local ped = PlayerPedId()
SetCorpseRagdollFriction(ped, 0.25)
```

## Research
```json
{
 "rva": "0x04BD5ED0",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x2735233A786B1BEF (SET_CORPSE_RAGDOLL_FRICTION)"
}
```
