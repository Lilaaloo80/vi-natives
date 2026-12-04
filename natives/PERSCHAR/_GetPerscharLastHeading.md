---
ns: PERSCHAR
confidence: rage.tools iter2-medium
---
## _GET_PERSCHAR_LAST_HEADING

```c
// 0x48DD2B067C5F1F11
float _GET_PERSCHAR_LAST_HEADING(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCDE70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns float +0xe0 of the spawned ped (+0x38) else stored record (+0x40), right after the +0xd0 vector _GET_PERSCHAR_POSITION reads from the same two objects. Script saves it as a float. Sorts _GET_PERSCHAR_INFO_HASH < x."
}
```
