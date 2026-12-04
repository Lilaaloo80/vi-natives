---
ns: POPULATION
confidence: rage.tools iter2-medium
---
## _REMOVE_GENERATED_POPULATION_CLEAR_VOLUME

```c
// 0xBA589ECC2CCB87A6
void _REMOVE_GENERATED_POPULATION_CLEAR_VOLUME(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04460D20",
 "calls": 77,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Same walk as 0x8C39 but matches the shape's volume id (+8), unlinks and destroys it: the inverse of 0x0FA7. Scripts pass _TAG_GET_VOLUME beside _RESET_VOLUME_RESTRICTION_TYPE and vehicle-generator re-enabling."
}
```
