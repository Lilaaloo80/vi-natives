---
ns: MISC
aliases: ["_ENABLE_WEATHER_PRESET"]
confidence: rage.tools iter1-stub
---
## _EXCLUDE_WEATHER_TYPE

```c
// 0x393BEE86D6E94CF2
void _EXCLUDE_WEATHER_TYPE(Hash weatherType);
```

## Parameters
* **weatherType**:

## Research
```json
{
 "rva": "0x03E84000",
 "calls": 48,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03E84000 no-op stub (lock acquire/release only, ignores weather hash); 48 calls pass rainy/storm hashes (rain,shower,drizzle,hurricane,Sandstorm) right after SET_WEATHER_TYPE(am_clear_au); sorts between EVOLVE_* and FADE_IN_* (rules out SET_WEATHER_TYPE_*)"
}
```
