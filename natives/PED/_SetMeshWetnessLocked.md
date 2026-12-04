---
ns: PED
aliases: ["_SET_MISSION_COMPANION_PED"]
confidence: verified-descriptive
---
## _SET_MESH_WETNESS_LOCKED

```c
// 0x1DE2344762D1AE35
void _SET_MESH_WETNESS_LOCKED(Ped ped, BOOL locked);
```

Sets or clears a lock flag on a ped's wetness mesh component. The flag is stored and read back; its effect on the rendered wetness is not established.

### Observed

The native resolves the ped, finds its component in slot 7 and writes the boolean to byte `+0x3B9` of that component: 1 for `true`, 0 for `false`. The byte is 0 by default and changes immediately.

### What the lock does not do

- It does not stop `ClearPedWetness` from clearing the wetness.
- It does not slow or stop the natural drying of `GetPedWetnessAmount`: with wetness set to 1.0, both an unlocked and a locked ped dropped by about 0.026 per second over 8 seconds.

### In scripts

Only one script uses it (a companion ped): it clears the lock when the companion leaves modes 1 to 3, and sets it when entering them, together with a friend-ped mode flag. The condition that the lock reacts to (rain, water or another environmental source) was not found.

## Parameters
* **ped**: The ped whose wetness mesh component receives the flag.
* **locked**: true to set the lock flag, false to clear it.

## Examples
Lock a ped's mesh wetness for a moment, then release it

```lua
local ped = PlayerPedId()
SetMeshWetnessLocked(ped, true)
Wait(500)
SetMeshWetnessLocked(ped, false)
```

## Research
```json
{
 "rva": "0x03E90C10",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 0,
 "estimate": "PED::_SET_MESH_WETNESS_LOCKED",
 "estimate_confidence": "low",
 "estimate_evidence": "143e96040 resolves the ped and writes the bool to byte +0x3b9 of component slot 7 (140fe83b0); only ufoseeker calls it, on its companion ped for modes 1-3; meaning unread"
}
```
