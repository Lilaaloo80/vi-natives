---
ns: VEHICLE
confidence: verified-medium
---
## SET_VEHICLE_DOOR_SHUT

```c
// 0xE02F15F695C3DB46
void SET_VEHICLE_DOOR_SHUT(Vehicle vehicle, int doorIndex, BOOL p2);
```

Shuts one door of a vehicle. The door index is the same as for `SET_VEHICLE_DOOR_OPEN`.

### Door index
| Index | Door |
| --- | --- |
| 0 | Front left (driver) |
| 1 | Rear left |
| 2 | Front right |
| 3 | Rear right |
| 4 | Hood |
| 5 | Trunk |

This is not the GTA V order, where 1 is the front right door and 2 the rear left one. On a two-door vehicle the passenger door is 2.

Tested in the game (build 1.0.2.1) on the vehicle the player used, a two-door and a four-door: each index opened and shut the door in the table. The other arguments were false.

## Parameters
* **vehicle**: The vehicle.
* **doorIndex**: The door: 0 front left, 1 rear left, 2 front right, 3 rear right, 4 hood, 5 trunk.
* **p2**:

## Research
```json
{
 "rva": "0x04A92E90",
 "calls": 135,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x6A3C24B91FD0EA09 (SET_VEHICLE_DOOR_SHUT)"
}
```
