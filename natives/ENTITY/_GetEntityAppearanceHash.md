---
ns: ENTITY
aliases: ["_GET_ENTITY_APPEARANCE_STATE"]
confidence: rage.tools iter2-medium
---
## _GET_ENTITY_APPEARANCE_HASH

```c
// 0x191D55E268D66BAE
int _GET_ENTITY_APPEARANCE_HASH(Entity entity);
```

Returns the 32-bit state hash stored on an entity's visual-state component, or 0 when the entity has none or no state was ever set.

This is the value written by `SetEntityBodyStateHash`. Scripts read it to avoid setting a state twice: they compare it with the state they want and call the setter only when it differs.

### Notes
- The value is read straight from the entity's visual-state component, so any hash the setter stored comes back unchanged.
- Vehicles carry a component: parked vehicles in the open world report the same default hash (`0x28F6ED2B`) until a state is set. Peds and entities without a component return 0.
- Pass an entity that exists; `DoesEntityExist` is the cheap guard.

## Parameters
* **entity**: The entity whose state hash is read.

## Return value
The entity's current state hash, or 0 when it has no visual-state component or none was set.

## Examples
Set a state only when the entity is not already in it

```lua
local wantedState = joaat('off')
if (GetEntityAppearanceState(entity) ~= wantedState) then
    SetEntityBodyStateHash(entity, wantedState)
end
```

## Research
```json
{
 "rva": "0x03C09A00",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "returns dword +0x4c of the entity drawable/light component 145162130, the field 0x0328 sets; scripts set it when it reads 0 then call 0xB89B(entity,1). Window AnimCurrentTime<X<AttachedTo forbids BODY_STATE."
}
```
