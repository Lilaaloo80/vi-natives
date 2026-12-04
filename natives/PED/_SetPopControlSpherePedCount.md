---
ns: PED
confidence: rage.tools estimate low
---
## _SET_POP_CONTROL_SPHERE_PED_COUNT

```c
// 0xB9C4B7B3F8775C43
void _SET_POP_CONTROL_SPHERE_PED_COUNT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BDB270",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores one global int 0x14a9e8ac8. Scripts pass 2 right before _SET_POP_CONTROL_SPHERE and 0 to reset; sorts after _SET_POP_CLOCK_TIME_OVERRIDE, before _SET_PROFILE_HASH_FOR_PED. Meaning of the int is a guess."
}
```
