---
ns: VEHICLE
confidence: verified-medium
---
## IS_VEHICLE_DRIVEABLE

```c
// 0xF09D8C864792D64E
BOOL IS_VEHICLE_DRIVEABLE(Vehicle vehicle, BOOL fireCheck, BOOL waterCheck);
```

Returns whether a vehicle is still usable: false for a null or non-vehicle handle and for a wrecked vehicle, true for an intact one. Two flags add extra conditions that make it return false.

### Behaviour observed

On a parked, intact vehicle the call returned true for all four combinations of the two flags. A null handle (0) and the player ped both returned false.

### Flags (from the native's code, not exercised in the game)

The handler passes the entity, `fireCheck` and `waterCheck` to an internal function. Both flags are tested as non-zero values.

- If `fireCheck` is set, the result is false when an internal lookup keyed on the vehicle reports a match. It is probably the vehicle being on fire. Scripts that pass true here also call IS_ENTITY_ON_FIRE / START_ENTITY_FIRE around it.
- If `waterCheck` is set, the result is false when a check on a vehicle state byte and a height comparison succeeds. It is probably the vehicle being submerged.
- Finally the vehicle's state code is read. No code means true. Otherwise it is true only when the code equals 8 and `fireCheck` is false. A wrecked vehicle therefore returns false.

The fire, water and wreck branches were not triggered in the game, so the readings above are inferred from the code and remain unconfirmed. Almost every script passes (false, false); about a fifth of calls pass true for the first flag.

## Parameters
* **vehicle**: The vehicle to check. A null handle or a non-vehicle entity makes the call return false.
* **fireCheck**: When true, a vehicle that is on fire is reported as not driveable (inferred from the code, not observed).
* **waterCheck**: When true, a submerged vehicle is reported as not driveable (inferred from the code, not observed).

## Return value
True if the vehicle can still be driven, false otherwise.

## Examples
Check that the nearest vehicle is still usable

```lua
local ped = PlayerPedId()
local vehicle = GetClosestVehicle(GetEntityCoords(ped, false), 60.0, 0, 70)
local usable = DoesEntityExist(vehicle) and IsVehicleDriveable(vehicle, false, false)
print(('Nearby vehicle usable: %s'):format(tostring(usable)))
```

## Research
```json
{
 "rva": "0x04A89B90",
 "calls": 2669,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xB86D29B10F627379 (IS_VEHICLE_DRIVEABLE)"
}
```
