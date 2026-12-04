---
ns: MOBILE
confidence: rage.tools exe-ghidra-medium
---
## _GET_MOBILE_PHONE_MODEL_FOR_PED

```c
// 0xC9C4698B309482AE
Hash _GET_MOBILE_PHONE_MODEL_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C18300",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(ped)->hash via ped item state; scripts compare result with GET_ENTITY_MODEL of entity in ped's left hand next to _GET_MOBILE_PHONE_STATE_FOR_PED==21, and put it in a phone state request struct"
}
```
