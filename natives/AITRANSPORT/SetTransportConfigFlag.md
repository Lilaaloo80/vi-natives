---
ns: AITRANSPORT
confidence: verified-medium
---
## SET_TRANSPORT_CONFIG_FLAG

```c
// 0xD9CCAFF54577E7DE
void SET_TRANSPORT_CONFIG_FLAG(Entity entity, int flagIndex, BOOL value);
```

Sets or clears one numbered transport configuration flag on an entity; GET_TRANSPORT_CONFIG_FLAG reads it back.

### Behaviour
Each entity carries a bitset of transport flags, indexed by the second parameter (bit index % 32 in dword index / 32 of a dword array). The native sets the bit when the third parameter is true and clears it when false. Setting a flag twice keeps it set, and neighbouring flags are not touched (flag 4 stayed unchanged while flag 3 was toggled).

### Flag meanings
The flag numbers are an engine enumeration with no name in the data; only flag 3 was toggled in the game, and its effect on the vehicle was not observed. Script usage only shows which flags scripts set: 54, 27, 60, 64, 56 and 50 are the most common, set on mission vehicles and peds at creation, often together with 77 and 48. Scripts set 77 on vehicles they create and a heist script deletes vehicles that lack it, which suggests 77 marks a vehicle owned by the script. Treat any flag as having an unknown side effect on vehicle or ped AI.

### Notes
Flags 67, 68 and 77 make the handler run an extra routine after setting the bit; that routine was not examined and those three flags were not toggled in these runs. Both natives take an entity; reading flag 77 on the player ped returned false.

## Parameters
* **entity**: The vehicle or ped whose transport flag is changed.
* **flagIndex**: Index of the transport flag (scripts use values from 3 up to at least 77).
* **value**: True to set the flag, false to clear it.

## Examples
Toggle a transport flag and put it back

```lua
local ped = PlayerPedId()
local vehicle = GetClosestVehicle(GetEntityCoords(ped, false), 60.0, 0, 70)
local flag = 3
local before = GetTransportConfigFlag(vehicle, flag)
SetTransportConfigFlag(vehicle, flag, not before)
local toggled = GetTransportConfigFlag(vehicle, flag)
SetTransportConfigFlag(vehicle, flag, before)
local restored = GetTransportConfigFlag(vehicle, flag)
print(('flag %d: %s -> %s -> %s'):format(flag, tostring(before), tostring(toggled), tostring(restored)))
```

## Research
```json
{
 "rva": "0x04BF95F0",
 "calls": 1724,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xBA8818212633500A (SET_TRANSPORT_CONFIG_FLAG)"
}
```
