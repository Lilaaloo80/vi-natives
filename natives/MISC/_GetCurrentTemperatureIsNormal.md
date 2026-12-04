---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_CURRENT_TEMPERATURE_IS_NORMAL

```c
// 0x8633229BB9084E2F
BOOL _GET_CURRENT_TEMPERATURE_IS_NORMAL();
```

## Return value

## Research
```json
{
 "rva": "0x03E85080",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: leaf, returns weather float 14ab49f68 == 0; twins 0x4022 (<0, _IS_COLD) and 0x9587 (>0, _IS_WARM) adjacent. story000: (cold || this) && value < 22 counts as cool weather. Temperature noun inferred from that test."
}
```
