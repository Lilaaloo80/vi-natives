---
ns: MISC
aliases: ["_GET_CURRENT_WEATHER_FORECAST_DAY"]
confidence: rage.tools iter2-medium
---
## _GET_CURRENT_WEATHER_SEASON_DAY

```c
// 0xA830EBBC8EF3BBB2
int _GET_CURRENT_WEATHER_SEASON_DAY();
```

## Return value

## Research
```json
{
 "rva": "0x03E85120",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Leaf returns int 14ab46140, zeroed by _SET_WEATHER_SEASON_WITH_DAY and _RESET_SCRIPT_WEATHER_TRANSITION; story000 calls SET_CLOUD_SETTINGS_OVERRIDE(this()+i) after _GET_RAINFALL_FORECAST_IN_HOURS(i*24). Day index within weather season."
}
```
