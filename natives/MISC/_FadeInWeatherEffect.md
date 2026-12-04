---
ns: MISC
aliases: ["SET_FOG_LEVEL", "_FADE_IN_TIMED_SCRIPT_EFFECT"]
confidence: rage.tools estimate low
---
## _FADE_IN_WEATHER_EFFECT

```c
// 0x8D8F3FA93F9BF140
void _FADE_IN_WEATHER_EFFECT(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E84040",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes secs*1000 to duration/remaining 14ab46498/c and target 1.0 to 14ab464a0, inside the weather global block (wetness 46220, puddles 46414, seasons 46538); native lib wrapper passes ms*0.001. Twin 2AD2. Effect noun guessed."
}
```
