---
ns: MISC
aliases: ["GET_EVENT_EXISTS"]
confidence: rage.tools r1-high
---
## _GET_WEATHER_TYPE_TEMPERATURE

```c
// 0x5071F60BB354A77E
float _GET_WEATHER_TYPE_TEMPERATURE(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E88A30",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Weather hash->index, reads its temperature (default 25.5); if arg2 and not _SHOULD_USE_METRIC_TEMPERATURE (same 145af8e80) returns x*1.8+32. Scripts lerp it over GET_CURR_WEATHER_STATE types, compare <22. GET_EVENT_EXISTS hash/behaviour mismatch."
}
```
