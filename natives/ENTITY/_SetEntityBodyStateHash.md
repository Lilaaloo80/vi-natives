---
ns: ENTITY
aliases: ["_SET_ENTITY_APPEARANCE_STATE"]
confidence: verified-medium
---
## _SET_ENTITY_BODY_STATE_HASH

```c
// 0x03281C279D719709
void _SET_ENTITY_BODY_STATE_HASH(Entity entity, int stateHash);
```

Stores a 32-bit state hash on an entity's visual-state component. On props the engine reapplies it to the object's parts; scripts use it to switch lit or animated props between named states such as off.

Scripts call it with a literal state hash or with `joaat('off')` to switch a prop off, and follow it with `SetEntityBodyStatePartsEnabled(entity, true)`. Read the current value back with `GetEntityAppearanceState`.

### Notes
- The hash is stored as is: any 32-bit value reads back unchanged, including 0.
- For prop entities the new hash is reapplied right away to each of the object's drawable parts. Other entity kinds only store the value.
- Entities without a visual-state component (peds for instance) ignore the call.
- A vehicle starts with a default hash of `0x28F6ED2B`; read it first and put it back when you are done.

## Parameters
* **entity**: The entity whose state is set.
* **stateHash**: The state to store, as a 32-bit hash; `joaat('off')` is the common value that scripts use to switch a prop off.

## Examples
Change a nearby vehicle's state hash, read it back and restore it

```lua
local out = GetPedNearbyVehicles(PlayerPedId(), nil)
local count, first, size = Memory.ReadScriptArray(out:ReadInt64(0))
if ((count or 0) == 0) then
    return
end
local vehicle = Memory.ReadEntity(first)
local previous = GetEntityAppearanceState(vehicle)
SetEntityBodyStateHash(vehicle, joaat('off'))
print(GetEntityAppearanceState(vehicle) == joaat('off'))
SetEntityBodyStateHash(vehicle, previous)
```

## Research
```json
{
 "rva": "0x03C130B0",
 "calls": 43,
 "arg_cells": 3,
 "return_cells": 0,
 "estimate": "ENTITY::_SET_ENTITY_BODY_STATE_HASH",
 "estimate_confidence": "low",
 "estimate_evidence": "(entity, hash): stores the hash at +0x4C of the entity's drawable/light component (FUN_145162130), clears +0x56, and for objects reapplies it to each part; scripts call it with state hashes then 0xB89B(entity,1)."
}
```
