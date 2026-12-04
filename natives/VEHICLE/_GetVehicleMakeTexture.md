---
ns: VEHICLE
confidence: rage.tools iter2-medium
---
## _GET_VEHICLE_MAKE_TEXTURE

```c
// 0xF5794C05D9290ABC
Any _GET_VEHICLE_MAKE_TEXTURE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A86A10",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Vehicle form of _GET_VEHICLE_MANUFACTURER_TEXTURE_FROM_MODEL: fitted make item (type 0x39) asset if set, else model -> make record DAT_14a922f38 asset; story000 pairs it with _GET_VEHICLE_MAKE_NAME_HASH text. Sorts MAKE_TEXT_INFO < x < MANUFACTURER."
}
```
