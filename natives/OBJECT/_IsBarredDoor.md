---
ns: OBJECT
confidence: rage.tools estimate low
---
## _IS_BARRED_DOOR

```c
// 0x6412EED4713A26E5
BOOL _IS_BARRED_DOOR(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD39C0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1; door record flags +0x34 & 0x200400 == 0x400, sibling of _IS_BREACHABLE_DOOR (0x40) and _IS_BROKEN_DOOR; heist script proceeds only when false. Sorts _IS_AWAITING_DEEPLINK < x < _IS_BREACHABLE_DOOR; adjective guessed."
}
```
