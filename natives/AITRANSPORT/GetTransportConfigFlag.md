---
ns: AITRANSPORT
confidence: verified-medium
---
## GET_TRANSPORT_CONFIG_FLAG

```c
// 0x33E332430C7D36D3
BOOL GET_TRANSPORT_CONFIG_FLAG(Entity entity, int flagIndex);
```

Returns whether one numbered transport configuration flag is set on an entity (see SET_TRANSPORT_CONFIG_FLAG).

### Behaviour
The result is a Lua boolean: true when the flag bit is set on the entity, false when it is clear or the entity has none. On the parked vehicle flags 18, 43, 48, 49, 67 and 77 read true (flags 0-95 scanned once), flag 3 read false; on the player ped flag 77 read false.

### Script usage
Scripts read 77 most often (a heist script deletes vehicles for which it is false, so the flag marks vehicles created by a script), then 44, 47, 54, 64, 66 and 3. Flag 3 is tested together with 'engine not running' before a script sets it. Individual flag meanings are not named anywhere in the data.

## Parameters
* **entity**: The vehicle or ped whose transport flag is read.
* **flagIndex**: Index of the transport flag, as set by SET_TRANSPORT_CONFIG_FLAG.

## Return value
True if the flag is set on the entity, false otherwise.

## Examples
Check whether a vehicle carries a script's ownership flag

```lua
local ped = PlayerPedId()
local vehicle = GetClosestVehicle(GetEntityCoords(ped, false), 60.0, 0, 70)
local vehicleFlag = GetTransportConfigFlag(vehicle, 77)
local pedFlag = GetTransportConfigFlag(ped, 77)
print(('flag 77: vehicle %s, ped %s'):format(tostring(vehicleFlag), tostring(pedFlag)))
```

## Research
```json
{
 "rva": "0x04BF4F60",
 "calls": 42,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xF382C92CCC1CCDBC (GET_TRANSPORT_CONFIG_FLAG)"
}
```
