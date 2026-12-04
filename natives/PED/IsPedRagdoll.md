---
ns: PED
confidence: verified-high
---
## IS_PED_RAGDOLL

```c
// 0xA7E3A4AAB81B1688
BOOL IS_PED_RAGDOLL(Ped ped);
```

Returns whether a ped is currently in ragdoll, that is limp and driven by physics instead of an animation.

Read only: it takes a single ped and returns a boolean. A ped that is standing, walking or playing an animation gives `false`; it turns `true` within a frame or two once a ragdoll request is accepted (for example `RequestRagdollForPed`) and goes back to `false` when the ragdoll ends. Game scripts call it constantly to hold back actions that would not make sense on a limp ped (tasks, combat orders, stun and grapple checks). It is valid on any ped, human or animal.

## Parameters
* **ped**: The ped to check.

## Return value
`true` while the ped is in ragdoll, `false` otherwise.

## Examples
Ragdoll the player and wait until the ragdoll shows

```lua
local ped = PlayerPedId()
local request = NativeBuffer(64)
request:WriteInt(0, joaat('script'))
request:WriteInt(4, 1500)
request:WriteInt(8, -1)
request:WriteInt(12, 0xAEF795DB)
RequestRagdollForPed(ped, request)
local started = GetGameTimer()
while (GetGameTimer() - started < 2500 and not IsPedRagdoll(ped)) do
    Wait(0)
end
print(('Ragdoll after %d ms: %s'):format(GetGameTimer() - started, tostring(IsPedRagdoll(ped))))
```

## Research
```json
{
 "rva": "0x04BD1410",
 "calls": 478,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x47E4E977581C5B55 (IS_PED_RAGDOLL)"
}
```
