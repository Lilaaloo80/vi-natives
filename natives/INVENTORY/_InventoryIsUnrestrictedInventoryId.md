---
ns: INVENTORY
aliases: ["_INVENTORY_QUERY_IS_NOT_LOCAL_ID"]
confidence: rage.tools estimate low
---
## _INVENTORY_IS_UNRESTRICTED_INVENTORY_ID

```c
// 0xDFD713058BEEB473
BOOL _INVENTORY_IS_UNRESTRICTED_INVENTORY_ID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8ACF0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: returns !(id class valid && top byte 0xD0), the exact negation of 0xB565 (_IS_RESTRICTED_INVENTORY_ID); exe IsScript<X<IsWeaponItemEquipped; scripts gate award claims and inventory use on it outside the tutorial"
}
```
