---
ns: VEHICLE
aliases: ["_GET_VEHICLE_PRESET_VALUE", "_GET_VEHICLE_PRESET_FITTED_ITEM_HASH"]
confidence: rage.tools estimate low
---
## _GET_VEHICLE_PRESET_MAKE_ITEM

```c
// 0xB5F440FBEDEBC47E
Hash _GET_VEHICLE_PRESET_MAKE_ITEM(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A870F0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: preset table DAT_14a922f18 (used by _APPLY_VEHICLE_PRESET_BY_HASH) by key; walks its item list, returns the hash of the first item passing the make (type 0x39) filter, else 0. Preset form of _GET_VEHICLE_FITTED_MAKE_ITEM. Sorts after PLATE_TYPE."
}
```
