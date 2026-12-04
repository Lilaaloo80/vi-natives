---
ns: ENTITY
confidence: verified-medium
---
## DOES_ENTITY_EXIST

```c
// 0xD1F0E9882BD42914
BOOL DOES_ENTITY_EXIST(Entity entity);
```

Returns true when the entity handle refers to an entity that currently exists in the world, and false for the null entity, for nil and for a handle that no longer resolves.

### Notes

The null entity (what `nil` passes, and what a search native such as `GetClosestVehicle` returns when it finds nothing) gives false at once. Any other handle is looked up in the game's entity pool; a handle that does not resolve gives false, and a live one is then checked to be an entity object. Scripts use it as a guard before touching a stored handle (`entity != default && DoesEntityExist(entity)`).

### Not covered

The false result for an entity that was deleted after being valid was not run: creating entities is asynchronous in this game and no shared entity could be deleted safely. It follows from the pool lookup in the handler.

## Parameters
* **entity**: The entity handle to check: a ped, vehicle or object returned by another native, or nil for the null entity.

## Return value
True if the handle resolves to an existing entity, false otherwise.

## Examples
Tell whether a nearby vehicle was found

```lua
local ped = PlayerPedId()
local coords = GetEntityCoords(ped, false)
local car = GetClosestVehicle(coords, 60.0, 0, 70)
if DoesEntityExist(car) then
    print('A vehicle is nearby')
else
    print('No vehicle within 60 m')
end
```

## Research
```json
{
 "rva": "0x03C07510",
 "calls": 16199,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xD42BD6EB2E0F1677 (DOES_ENTITY_EXIST)"
}
```
