---
ns: MISC
aliases: ["_GET_ESTATE_ENTRY_GUID"]
confidence: rage.tools estimate low
---
## _GET_ESTATE_GUID

```c
// 0x38C1AF6813EE286F
Any _GET_ESTATE_GUID(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445DEA0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: estate def (1414d9d20) -> group record in 147bd5a40; returns the 16-byte GUID at +0x2C when +0x28 is this estate, else from the 0x14-stride {hash, guid} sub-list; read twin of 2F4A, GUID goes to _TELEMETRY_SHOP_ITEM_EQUIPPED"
}
```
