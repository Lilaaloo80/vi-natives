---
ns: PED
confidence: verified-medium
---
## SET_PED_CAN_RAGDOLL_FROM_PLAYER_IMPACT

```c
// 0x16F545DA2066C11A
void SET_PED_CAN_RAGDOLL_FROM_PLAYER_IMPACT(Ped ped, BOOL toggle);
```

Controls whether the player's body collisions (running into the ped) can knock this ped into ragdoll. false makes the ped hold its ground against the player.

### Behaviour

The native sets or clears one flag in the ped's engine data (bit 0x4 of a flags field, set when the argument is false). In a test, the flag read 0 by default, 4 after `false` and 0 again after `true`.

This only concerns impacts caused by the player; other causes of ragdoll (explosions, bullets, vehicles, ragdoll requests from script) are governed by `SetPedCanRagdoll` and the ragdoll blocking flags. The effect itself, the ped being shoved by the player, was not exercised in the game; only the stored flag was observed.

Scripts of the game pass false for most scripted allies and mission peds (about three calls in four).

## Parameters
* **ped**: The ped to change.
* **toggle**: false stops the player's impact from ragdolling the ped; true allows it.

## Examples
Make a ped stand against the player's pushes

```lua
local ped = PlayerPedId()
SetPedCanRagdollFromPlayerImpact(ped, false)
```

## Research
```json
{
 "rva": "0x04BD8330",
 "calls": 198,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xDF993EE5E90ABA25 (SET_PED_CAN_RAGDOLL_FROM_PLAYER_IMPACT)"
}
```
