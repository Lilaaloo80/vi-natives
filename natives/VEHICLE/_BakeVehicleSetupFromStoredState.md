---
ns: VEHICLE
aliases: ["_AUDIO_GET_ID_FROM_INDEX"]
confidence: rage.tools iter2-medium
---
## _BAKE_VEHICLE_SETUP_FROM_STORED_STATE

```c
// 0xECAB6CD21D966CC2
Hash _BAKE_VEHICLE_SETUP_FROM_STORED_STATE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A7F180",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(id)->setup: 1424ef650 finds the record _ADD_VEHICLE_TO_STORED_VEHICLES made (list 14a4b9c30), 1432e8450 builds a setup in pool 14a4a03c8; twin of 0x07F7 item-0 path. Scripts then _EQUIP_VEHICLE_SETUP_IF_VALID."
}
```
