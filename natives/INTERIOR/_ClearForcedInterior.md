---
ns: INTERIOR
confidence: rage.tools iter2-stub
---
## _CLEAR_FORCED_INTERIOR

```c
// 0x8CD770D90B402AE8
void _CLEAR_FORCED_INTERIOR(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445C8B0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Stub: handler takes the script lock and returns. Scripts call (interior, 1) beside PIN_INTERIOR_IN_MEMORY/IS_VALID_INTERIOR; name only keeps order CLEAR_FORCED_EVENT < x < CLEAR_GENERATED_POPULATION_*."
}
```
