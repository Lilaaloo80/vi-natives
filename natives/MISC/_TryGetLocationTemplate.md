---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_TEMPLATE

```c
// 0x1D3E605C8C266E8F
BOOL _TRY_GET_LOCATION_TEMPLATE(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04509F50",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Location entry by id in *0x149e25720, out = 64-bit value at entry +0x18; shared.cs passes ids from 0x8C7E/0x45E7/0x65C6/_GET_GLOBAL_SETTINGS_SLOT_ID and uses the value as the type to construct (vs 0xA46FAA0E1AFF04C3). Noun guessed."
}
```
