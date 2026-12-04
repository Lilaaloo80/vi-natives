---
ns: PED
confidence: rage.tools estimate low
---
## _SHOULD_PED_DEFER_INTERACTION

```c
// 0x62F1DE37E51C3AF3
BOOL _SHOULD_PED_DEFER_INTERACTION(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BDBF40",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: law comp slot 0x10: true when byte +0x247 set, or arg set and +0x248 set (siblings +0x244/+0x245). story000 tests (ped,1) on player and partner to refuse starting an interaction. Window ShootTrigger..<x<ShouldPerschar."
}
```
