---
ns: POPULATION
confidence: rage.tools estimate low
---
## _POPULATION_RESET_PERSCHAR_DENSITY

```c
// 0xC5F52DB2A1AC9E26
void _POPULATION_RESET_PERSCHAR_DENSITY();
```

## Research
```json
{
 "rva": "0x04BD38D0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: writes 1.0 to manager 14a4b9c50 +0x138; reset twin of 0x710D; worldevents calls it instead of 0x710D when the level >= 1.0, armoured-truck heist at cleanup; noun follows the POPULATION_ block"
}
```
