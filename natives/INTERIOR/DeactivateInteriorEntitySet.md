---
ns: INTERIOR
confidence: corroborated
---
## DEACTIVATE_INTERIOR_ENTITY_SET

```c
// 0xF85AE000CC47E5D3
void DEACTIVATE_INTERIOR_ENTITY_SET(Interior interior, int entitySetHash, BOOL remove);
```

Deactivates a named entity set of an interior, taking it out of the interior's list of active sets. Does nothing if the set is not currently active in that interior.

### Notes
- Counterpart of `ActivateInteriorEntitySet` and `IsInteriorEntitySetActive`; scripts call it with the interior from `GetInteriorAtCoords` and a set hash, usually after checking `IsInteriorEntitySetActive`.
- Scripts pass `true` for the last argument in 358 of 362 calls.
- Code: the handler takes the native lock, checks that the interior handle is positive and refers to a live interior, then looks the hash up in that interior's list of entity sets. When the hash is not in the list the call returns without effect. When it is found and the last argument is true, the entry is removed from the list; otherwise the entry is only flagged. The meaning of the flag was not worked out, and the removal also depends on a global switch whose purpose is unknown. What the player sees change in the interior was not observed.

### Not verified
A call on an active set was not observed: the interior at the player's position had none of the set hashes scripts use active, so only the no-op case was run (it did not fault and the set stayed inactive).

## Parameters
* **interior**: Interior handle, as returned by GetInteriorAtCoords.
* **entitySetHash**: Hash of the entity set to deactivate.
* **remove**: Scripts pass true almost always. In the code, true removes the set from the interior's list outright, false only flags it.

## Examples
Turn an entity set off if it is on

```lua
local interior = GetInteriorAtCoords(GetEntityCoords(PlayerPedId(), false))
local setHash = 0xB6942B0C
if IsInteriorEntitySetActive(interior, setHash) then
    DeactivateInteriorEntitySet(interior, setHash, true)
end
```

## Research
```json
{
 "rva": "0x03E93140",
 "calls": 372,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x33B81A2C07A51FFF (DEACTIVATE_INTERIOR_ENTITY_SET)"
}
```
