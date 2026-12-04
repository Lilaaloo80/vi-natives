---
ns: OBJECT
confidence: rage.tools estimate low
---
## _CLEAR_PENDING_OBJECT_STATE

```c
// 0xB80152FBA17FCA26
void _CLEAR_PENDING_OBJECT_STATE(Object p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC86C0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: resolves the object, gets its GUID (vfunc +0x78) and removes that GUID's record from the registry at 14a9ec900 that 0x3CF6 clears by area and 0x4792 fills; scripts call it on placed entities before resetting their state. Noun guessed."
}
```
