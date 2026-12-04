---
ns: GRAPHICS
confidence: rage.tools estimate low
---
## _SET_SCRIPT_RENDER_SCALE_LIMIT

```c
// 0x263FB676CF507EBB
void _SET_SCRIPT_RENDER_SCALE_LIMIT(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A97C20",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores the float in global 146dc9b8c; 143107360 mins it with two other factors to produce the two per-frame scale values at 146ab4cd8/cdc; clubmeet sets 0.8 when activating heavy tag scopes; render meaning unverified"
}
```
