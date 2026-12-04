---
ns: VEHICLE
aliases: ["_HAS_NAMED_VEHICLE_STATE"]
confidence: rage.tools iter2-medium
---
## _HAS_NAMED_VEHICLE_CONTROL_INPUT

```c
// 0xFC9D0AD97D30A03C
BOOL _HAS_NAMED_VEHICLE_CONTROL_INPUT(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A88110",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Lights/siren comp: true when its +0x6c/+0x70 list (0x28 entries) holds the hash; scripts then call _CLEAR_NAMED_VEHICLE_CONTROL_INPUT(veh, same hash, 0, 0). Noun from that clear twin; sorts _HAS_LOCKS_FOR_GUID < x < _HAS_NITROUS."
}
```
