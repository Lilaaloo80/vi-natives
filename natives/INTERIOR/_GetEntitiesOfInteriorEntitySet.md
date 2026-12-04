---
ns: INTERIOR
aliases: ["_GET_ENTITY_FROM_INTERIOR"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_ENTITIES_OF_INTERIOR_ENTITY_SET

```c
// 0xE981890A1D04A3A6
Any _GET_ENTITIES_OF_INTERIOR_ENTITY_SET(int interior, Hash entitySetHash);
```

Returns the entities that belong to an active entity set of an interior, as a script array of entity handles, or 0 when the set is not active in that interior.

### Notes
- Scripts pass the interior from `GetInteriorAtCoords` and an entity set hash, often right after `ActivateInteriorEntitySet` or `IsInteriorEntitySetActive` with the same hash.
- Scripts test the result with `== 0` and `.Length == 0`, then iterate it with a foreach whose elements are two cells wide (an entity handle).
- Code: the handler takes the native lock, checks that the interior handle is positive and refers to a live interior, and looks the hash up in the interior's list of entity sets (the same list `IsInteriorEntitySetActive` searches). If it is absent the result is 0. Otherwise the interior's entities for that set are collected into a newly allocated script array and its address is returned. The handler does not read the current script thread.

### Not verified
The array result was never observed. In the game, interior 580865 at the player's position had none of the hashes 0xB6942B0C, 0xE882B940 and 0x2E283378 active, so each call returned 0.

## Parameters
* **interior**: Interior handle, as returned by GetInteriorAtCoords.
* **entitySetHash**: Hash of the entity set whose entities are wanted.

## Return value
A script array of entity handles, or 0 if the set is not active in the interior.

## Examples
Check whether an entity set has any entities

```lua
local interior = GetInteriorAtCoords(GetEntityCoords(PlayerPedId(), false))
local entities = GetEntitiesOfInteriorEntitySet(interior, 0xB6942B0C)
if entities == 0 then
    print('Entity set is not active')
end
```

## Research
```json
{
 "rva": "0x03E85420",
 "calls": 25,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Resolves interior handle in pool 149e576c8, finds entity set by hash (shared with ACTIVATE/IS_INTERIOR_ENTITY_SET_ACTIVE), collects the set's entities into a script array. Scripts call it with GET_INTERIOR_AT_COORDS and a set hash after IS_INTERIOR_ENTITY_SET_ACTIVE.",
 "estimate": "INTERIOR::_GET_ENTITY_FROM_INTERIOR",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: (interior handle, hash) -> handle: interior pool DAT_149e576c8, list at +0xfc/+0x100 searched for the hash (141425530), object +0xc8 -> 142663890 -> 140aeb590 pool DAT_14abc47d8 -> script handle; used with GET_INTERIOR_AT_COORDS, IS_VALID_INTERIOR, SET_ENTITY_VISIBLE; sorts between _GET_ELEMENTS_OF_OUTFIT and _GET_ENTITY_FROM_ITEM"
}
```
