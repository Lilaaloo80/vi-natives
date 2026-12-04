---
ns: MISC
aliases: ["SET_LIGHTNING_LEVEL", "_FADE_OUT_TIMED_SCRIPT_EFFECT"]
confidence: rage.tools estimate low
---
## _FADE_OUT_WEATHER_EFFECT

```c
// 0x2AD2076436266599
void _FADE_OUT_WEATHER_EFFECT(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E84090",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: same globals as 8D8F (14ab46498/c = secs*1000) with target 0.0 at 14ab464a0: the fade-out twin, in the weather global block. Native lib wrapper passes ms*0.001. Effect noun guessed; window EXCLUDE_WEATHER_TYPE..FETCH_OUTFIT."
}
```
