---
ns: POPULATION
confidence: rage.tools iter2-medium
---
## _CLEAR_GENERATED_POPULATION_IN_SCRIPT_AREA

```c
// 0xFD5D0406E0A81C8A
void _CLEAR_GENERATED_POPULATION_IN_SCRIPT_AREA(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445C8F0",
 "calls": 50,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Resolves the script area shape and merges it into one of 40 0x490-byte zone groups (14a172c50) whose flag +0xa9 equals the bool, or opens a new group. Undone by 0x8C39; pool enabled by 0x3710. Scripts pair it with _CLEAR_SCRIPT_AREA_OF_ENTITIES."
}
```
