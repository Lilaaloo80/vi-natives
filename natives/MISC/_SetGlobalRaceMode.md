---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_GLOBAL_RACE_MODE

```c
// 0xCFC712C3B62452DB
void _SET_GLOBAL_RACE_MODE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8FAA0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: on change stores bool 1492e155c, a scale (1.0 on/3.0 off), the range multiplier 146bce968 (3.0 on/1.0 off) and calls 0x2C29's limit setter with 32 or -1; dirt-race finale sets 1 at start, 0 on cleanup."
}
```
