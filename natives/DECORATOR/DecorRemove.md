---
ns: DECORATOR
confidence: verified-medium
---
## DECOR_REMOVE

```c
// 0x85F775E2D4580A78
BOOL DECOR_REMOVE(Entity entity, int key);
```

Removes a decorator value from an entity, so DECOR_EXIST_ON turns false and the getters read 0 again.

### Return value
The result does not say whether the key was present. The handler (0x14267EAF0) looks up the entity's decorator list, deletes the key's node from it if found, and returns true whenever the entity has such a list. The list is deleted once its last key is removed.

Observed: true after removing a stored key; true again for a key that was already removed while the entity still held another decorator (ped, then vehicle); false for entity 0; false once on a ped whose last decorator had just been removed. In later runs the same sequence kept returning true, and a nearby vehicle returned true even before anything was set, so other scripts had probably left decorators on those entities: the result depends on the entity's whole decorator list, not on the key.

### Behaviour
Only the given key is removed; other keys on the entity keep their values. Not checked: removing a key of another decorator type (bool, float, string).

## Parameters
* **entity**: The entity to remove the decorator from.
* **key**: Joaat hash of the decorator name to remove.

## Return value
True if the entity has a decorator list (the key need not be present), false if the entity handle is invalid or the entity has no decorators.

## Examples
Clear a decorator from the player ped

```lua
local ped = PlayerPedId()
local key = 0x45EEBD7D
DecorSetInt(ped, key, 7)
local removed = DecorRemove(ped, key)
print(removed, DecorExistOn(ped, key), DecorGetInt(ped, key))
```

## Research
```json
{
 "rva": "0x03CDA720",
 "calls": 118,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x2BA7F5877A088A1D (DECOR_REMOVE)"
}
```
