---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_RAIN_PUDDLE_LEVEL

```c
// 0xDBF781FADEF18E60
float _GET_RAIN_PUDDLE_LEVEL();
```

## Return value

## Research
```json
{
 "rva": "0x03E870B0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns float global 14ab49510 that the renderer copies into shader globals; vehicletip gives dry-road tips only when <= 0.2 and not night. Window GET_RAIN_LEVEL..GET_RAINFALL_FORECAST_IN_HOURS; noun puddle/wetness a guess."
}
```
