---
ns: MISC
confidence: rage.tools iter2-medium
---
## _GET_CURRENT_TEMPERATURE_IS_WARM

```c
// 0x95870E1A0ED5FA36
BOOL _GET_CURRENT_TEMPERATURE_IS_WARM();
```

## Return value

## Research
```json
{
 "rva": "0x03E850D0",
 "calls": 7,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Leaf: returns 0 < weather float 14ab49f68, the > 0 twin of 0x4022 (< 0) and 0x8633 (== 0). story000 picks warm lines on it, else tests GET_RAIN_LEVEL, and lowers a convertible roof. Cold<Normal<Warm keeps executable order."
}
```
