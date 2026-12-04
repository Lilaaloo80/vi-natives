---
ns: MISC
aliases: ["_GET_FORCED_WEATHER"]
confidence: rage.tools iter1-high
---
## _GET_WEATHER_OVERRIDE

```c
// 0x0A2C87B322A9F541
void _GET_WEATHER_OVERRIDE(Hash* p0, Hash* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E88890",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03E88890->0x143eaf180 writes hashes from weather table 0x14ab45eb8 for forced index 0x14ab461cc and override index 0x14ab461b0 (shared with _IS_WEATHER_TYPE_OVERRIDDEN); RDR3 _GET_FORCED_WEATHER breaks window; sits strictly between _GET_WEATHER_NAME and _GET_WEATHER_TYPE_* [RDR2 same native: _GET_FORCED_WEATHER] [RDR"
}
```
