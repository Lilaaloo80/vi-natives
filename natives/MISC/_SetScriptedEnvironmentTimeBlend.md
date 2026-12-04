---
ns: MISC
confidence: rage.tools iter2-medium
---
## _SET_SCRIPTED_ENVIRONMENT_TIME_BLEND

```c
// 0xE9A47BB4FEA07BFB
void _SET_SCRIPTED_ENVIRONMENT_TIME_BLEND(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E91680",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Script's env-preset stage: duration (+0x14) * t moves the clock through the ADD_TO_CLOCK_TIME helper; scripts call it with the same 0..1 lerp as SET_SNOW. Twin of 0xB95D. Window SET_RANDOM_WEATHER_TYPE..SET_SNOW."
}
```
