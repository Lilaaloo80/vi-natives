---
ns: VEHICLE
aliases: ["_SET_BIKE_LOCKED_TO_STAND", "_SET_BIKE_EASY_TO_LAND"]
confidence: rage.tools iter1-official
---
## SET_BIKE_EASY_TO_LAND

```c
// 0x4BC5A54C77EE34E7
void SET_BIKE_EASY_TO_LAND(Vehicle p0, BOOL toggle);
```

## Parameters
* **p0**:
* **toggle**:

## Research
```json
{
 "rva": "0x04A8E500",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8E500 (3/0): resolves Vehicle, gates types 7..8 (bikes/bicycles), fetches SET_BIKE_ON_STAND bike comp 0x145504340 and sets +0x10 bit 11. Matches GTA5 VEHICLE::SET_BIKE_EASY_TO_LAND (3/0), immediately before SET_BIKE_ON_STAND in handler and impl order."
}
```
