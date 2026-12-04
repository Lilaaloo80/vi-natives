---
ns: ENTITY
confidence: verified-high
---
## GET_ENTITY_COORDS

```c
// 0x6C660BB25792A0F9
Vector3 GET_ENTITY_COORDS(Entity entity, BOOL ignoreVehicle);
```

Returns the world position of an entity: a ped, a vehicle or an object.

For a ped sitting in a vehicle, the second parameter picks which position comes back: `false` gives the vehicle's position, `true` the ped's own position in its seat. It changes nothing for a ped on foot or for any other entity. This is not the `alive` flag of earlier games.

A null or unknown entity gives `vector3(0, 0, 0)` rather than an error, so check `DOES_ENTITY_EXIST` first when the entity may be gone. The game's scripts pass `false` in nearly every call.

## Parameters
* **entity**: The entity to read.
* **ignoreVehicle**: For a ped in a vehicle: false gives the vehicle's position, true the ped's own position. No effect otherwise.

## Return value
The entity's position in world coordinates, or vector3(0, 0, 0) for a null or unknown entity.

## Examples
Print where the player is:

```lua
local ped = PlayerPedId()
local coords = GetEntityCoords(ped, false)
print(('Player at %.2f, %.2f, %.2f'):format(coords.x, coords.y, coords.z))
```

Distance to the closest vehicle:

```lua
local here = GetEntityCoords(PlayerPedId(), false)
local vehicle = GetClosestVehicle(here, 50.0, 0, 70)
if DoesEntityExist(vehicle) then
    local distance = #(GetEntityCoords(vehicle, false) - here)
    print(('Closest vehicle: %.1f m away'):format(distance))
end
```

In a vehicle, the second parameter tells the seat from the vehicle:

```lua
local ped = PlayerPedId()
local vehiclePosition = GetEntityCoords(ped, false)
local seatPosition = GetEntityCoords(ped, true)
print(('The seat is %.2f m from the vehicle position'):format(#(seatPosition - vehiclePosition)))
```

## Research
```json
{
 "rva": "0x03C09D00",
 "calls": 31227,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xA86D5F069399F44D (GET_ENTITY_COORDS)"
}
```
