---
ns: VEHICLE
confidence: rage.tools iter1-medium
---
## _GET_VEHICLE_MANUFACTURER_TEXTURE_FROM_MODEL

```c
// 0x925CCED065F1D275
Hash _GET_VEHICLE_MANUFACTURER_TEXTURE_FROM_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A86A70",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04A86A70 (impl 0x04aab140): DAT_14a922f30 modelHash -> make key +0xb4 -> DAT_14a922f38 make record +0x28 via SharedBy15_TextBlockRequest (1/1 cells); model twin of 0xF5794C05 (vehicle form), both paired w/ _GET_VEHICLE_MAKE_NAME_HASH* in shared.story000.cs:70560/70567."
}
```
