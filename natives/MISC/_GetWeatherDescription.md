---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_WEATHER_DESCRIPTION

```c
// 0x12BE9A65F39CEAC2
Any _GET_WEATHER_DESCRIPTION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E88700",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: weather hash -> table index (0x38 stride), returns 64-bit label at UI record +0x30 -> +0x18; siblings read +0x8 (_GET_WEATHER_NAME), +0x10 (_AT_NIGHT), +0x20 (_ICON). gamemodes binds it to a weather UI field. Sorts before _GET_WEATHER_ICON."
}
```
