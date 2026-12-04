---
ns: NETWORK
confidence: rage.tools estimate low
---
## _GET_LIST_OF_ONLINE_ITEMS

```c
// 0x2721C52BC1154ECB
int _GET_LIST_OF_ONLINE_ITEMS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C134F0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: same manager slot 2 that 0x942D refreshes; returns 1 busy, 2 not ready, 3 ready and appends one 8-byte string-like entry per item to the array; gamemodes polls it beside _GET_SUBSCRIPTION_STATUS and SC inbox reads."
}
```
