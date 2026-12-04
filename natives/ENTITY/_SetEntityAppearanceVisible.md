---
ns: ENTITY
aliases: ["_SET_ENTITY_AUXILIARY_LIGHTS_ENABLED", "_SET_ENTITY_BODY_STATE_PARTS_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_APPEARANCE_VISIBLE

```c
// 0xB89B3E498232E254
void _SET_ENTITY_APPEARANCE_VISIBLE(Entity entity, BOOL enabled);
```

Switches on or off every drawable part and every light of a prop that carries a visual-state component; scripts enable them right after giving the prop a state with SetEntityBodyStateHash.

The script sets a state first, then enables the parts so the prop shows it: `SetEntityBodyStateHash(prop, state)` followed by `SetEntityBodyStatePartsEnabled(prop, true)`. Passing `false` turns the same parts off again.

### Notes
- It flips one flag bit on each drawable part and on each entry of the light list of the entity's visual-state component; it does not change the state hash.
- On an entity that has the component but no parts, such as a parked vehicle, the call does nothing visible. On an entity without the component, such as a ped, it is ignored.
- Any non-zero value counts as true.

## Parameters
* **entity**: The prop whose parts are switched.
* **enabled**: true to enable all of its drawable parts and lights, false to disable them.

## Examples
Show a prop in a state, then switch its parts back off

```lua
SetEntityBodyStateHash(prop, joaat('off'))
SetEntityBodyStatePartsEnabled(prop, true)
Wait(2000)
SetEntityBodyStatePartsEnabled(prop, false)
```

## Research
```json
{
 "rva": "0x03C13130",
 "calls": 95,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: comp 145162130 (as 0x0328): sets bit 1 on every part (+0x30) and light entry (+0x40, +0x44). Scripts clear it after shooting a prop. PARTS_ENABLED sorted before 0x0328 _..._STATE; VISIBLE sorts State<X<BehaviourFlag."
}
```
