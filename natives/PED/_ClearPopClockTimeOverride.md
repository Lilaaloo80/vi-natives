---
ns: PED
aliases: ["_CLEAR_POPULATION_TIME_OVERRIDE"]
confidence: rage.tools estimate low
---
## _CLEAR_POP_CLOCK_TIME_OVERRIDE

```c
// 0x3063EDA694C26A7B
void _CLEAR_POP_CLOCK_TIME_OVERRIDE();
```

## Research
```json
{
 "rva": "0x04BC87E0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: resets the {h,m,s} time at 0x14926ac90 to 0 and clears enable byte 0x14926aca0, exactly what _SET_POP_CLOCK_TIME_OVERRIDE sets. Scripts call it right after CLEAR_POP_CONTROL_SPHERE; consumer not traced, POP noun inferred."
}
```
