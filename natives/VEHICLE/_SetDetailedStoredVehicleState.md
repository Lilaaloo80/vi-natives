---
ns: VEHICLE
aliases: ["_SET_DATABASE_ITEM_FLAGGED", "_SET_DATABASE_KEY_RESERVED"]
confidence: rage.tools iter2-medium
---
## _SET_DETAILED_STORED_VEHICLE_STATE

```c
// 0xBEDBDBFD91A69E2E
BOOL _SET_DETAILED_STORED_VEHICLE_STATE(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8EE90",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW noun: stored vehicle-state record id; true ORs 0xfc into mask +0 and flags +8 unless 50 unowned records already have it (returns false); false masks +8 to 3. Getter 0xD538. Window SetDeployedWeaponAmmoType..SetDisableExplode."
}
```
