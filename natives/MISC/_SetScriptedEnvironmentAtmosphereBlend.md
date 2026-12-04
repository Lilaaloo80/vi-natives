---
ns: MISC
aliases: ["_SET_SCRIPTED_ENVIRONMENT_MODIFIER_BLEND"]
confidence: rage.tools iter2-medium
---
## _SET_SCRIPTED_ENVIRONMENT_ATMOSPHERE_BLEND

```c
// 0xB95D6C052D41C9D1
void _SET_SCRIPTED_ENVIRONMENT_ATMOSPHERE_BLEND(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E91630",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Script's env-preset stage: for each listed param calls the _SET_ATMOSPHERE_TIMECYCLE_PARAM helper (144343870) with lerp(from,to,t). Scripts feed a 0..1 lerp beside SET_SNOW. Window SET_RANDOM_WEATHER_TYPE..SET_SNOW."
}
```
