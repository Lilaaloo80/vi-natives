---
ns: VEHICLE
aliases: ["_GET_VEHICLE_FITTED_ITEM_HASH"]
confidence: rage.tools iter2-medium
---
## _GET_VEHICLE_FITTED_MAKE_ITEM

```c
// 0xC5FDA9F7CD48D9FF
Hash _GET_VEHICLE_FITTED_MAKE_ITEM(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A86720",
 "calls": 49,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Vehicle comp 0x1E: finds the fitted item passing the type-0x39 filter (0x13B0C109) that _GET_VEHICLE_MAKE_NAME_HASH uses, returns its item hash (+0x10), 0 if none; scripts compare to fixed hashes. Window GET_VEHICLE_ESTIMATED_MAX_SPEED..INDIVIDUAL_DOOR."
}
```
