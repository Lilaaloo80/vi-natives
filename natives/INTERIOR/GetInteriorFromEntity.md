---
ns: INTERIOR
confidence: verified-medium
---
## GET_INTERIOR_FROM_ENTITY

```c
// 0xA89B909E4BE89767
Interior GET_INTERIOR_FROM_ENTITY(Entity entity);
```

Returns the handle of the interior the given entity is currently in, or 0 when the entity is not inside any interior.

### Notes
- The handler takes the native lock and resolves the entity's interior location (stored in the entity at offsets +0xA0/+0xA4) through the interior pool into a script handle. It does not touch the current script thread.
- Returns 0 for an invalid or null entity, and for an entity outside any interior.
- Scripts use the result with `IsValidInterior` or a `== 0` comparison as an 'is outside' test, and compare it with `GetInteriorAtCoords` results.
- `GetInteriorAtCoords` can return a valid handle at a position where the entity is not actually inside that interior; this native reflects where the entity currently is.

### Not verified
A positive result (entity actually inside an interior) was not observed: all runs were done with the player on the street.

## Parameters
* **entity**: The entity (ped, vehicle or object) to query.

## Return value
The interior handle the entity is in, or 0 if it is not in an interior or the entity is invalid.

## Examples
Check whether the player is inside a building

```lua
local ped = PlayerPedId()
local interior = GetInteriorFromEntity(ped)
local inside = IsValidInterior(interior)
print(('Interior handle %s, inside: %s'):format(tostring(interior), tostring(inside)))
```

## Research
```json
{
 "rva": "0x03E85E00",
 "calls": 1039,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xB417689857646F61 (GET_INTERIOR_FROM_ENTITY)"
}
```
