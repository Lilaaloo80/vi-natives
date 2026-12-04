---
ns: VEHICLE
aliases: ["_RESET_VEHICLE_CUSTOM_TEXTURE", "_RESET_VEHICLE_APPEARANCE"]
confidence: rage.tools estimate low
---
## _RESET_VEHICLE_NUMBER_PLATE_TEXT

```c
// 0x627BE048D91DF1C7
void _RESET_VEHICLE_NUMBER_PLATE_TEXT(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8D8A0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: sets an empty string on the vehicle drawable's text field (setter shared with _SET_SIGN_TEXT_LABEL), reseeds from QueryPerformanceCounter, refreshes +0x508, re-applies the fitted item; shared.cs calls it once at a respray after CLEAR_PLAYER_WANTED_LEVEL."
}
```
