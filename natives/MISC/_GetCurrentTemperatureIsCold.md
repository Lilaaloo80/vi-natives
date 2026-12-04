---
ns: MISC
aliases: ["_GET_CURRENT_WEATHER_IS_BLENDING"]
confidence: rage.tools iter2-medium
---
## _GET_CURRENT_TEMPERATURE_IS_COLD

```c
// 0x40221393C9671267
BOOL _GET_CURRENT_TEMPERATURE_IS_COLD();
```

## Return value

## Research
```json
{
 "rva": "0x03E85030",
 "calls": 18,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Leaf: returns weather float 14ab49f68 < 0; twins 0x8633 (== 0, _IS_NORMAL) and 0x9587 (> 0). Scripts gate cool-weather ambient lines on it beside SET_WEATHER_TYPE. Sorts after _GET_CRIME_DISPATCH_TYPE_FOR_PLAYER, Cold<Normal<Warm."
}
```
