---
ns: MISC
aliases: ["WATER_OVERRIDE_SET_STRENGTH"]
confidence: rage.tools estimate low
---
## _SET_WEATHER_TIME_SCALE

```c
// 0x4D39395F74FBE457
void _SET_WEATHER_TIME_SCALE(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E91F70",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stub-like leaf storing the float in 0x149e6ffdc, read by no other native; gamemodes sets 1.0 and 0.0 around a mode; sits _SET_WEATHER_SEASON < x < _SET_WEATHER_TYPE_FROZEN; consumer not traced."
}
```
