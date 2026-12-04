---
ns: VEHICLE
confidence: rage.tools iter1-medium
---
## _GET_VEHICLE_MARKET_SEGMENT_FROM_MODEL

```c
// 0x8EA42ED715E314E3
Hash _GET_VEHICLE_MARKET_SEGMENT_FROM_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A86B20",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04A86B20->0x04aaaf60: searches model table 0x14a922f30 (+0x19 enabled), returns u32 hash at info+0x1c; shared.cs switches on 5 hashes for localized UI labels paired with year. Window GET_VEHICLE_LAYOUT_HASH..GET_VEHICLE_MODEL_NUMBER_OF_SEATS; not float stats."
}
```
