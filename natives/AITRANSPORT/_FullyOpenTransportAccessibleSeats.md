---
ns: AITRANSPORT
aliases: ["_FREEZE_VEHICLE_AUDIO_CLEAR_COUNTER", "_FREEZE_VEHICLE_CLEAR_DOOR_OVERRIDE"]
confidence: rage.tools estimate low
---
## _FULLY_OPEN_TRANSPORT_ACCESSIBLE_SEATS

```c
// 0x29BCE81127E769D6
void _FULLY_OPEN_TRANSPORT_ACCESSIBLE_SEATS(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF2C00",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: zeroes int +8 of the vehicle's +0xF38 transport record, the field SET_TRANSPORT_ACCESSIBLE_SEAT_FLAGS writes, and frees the record when empty; script else-branch of that native. Clear/Reset verbs fall outside the F..G window."
}
```
