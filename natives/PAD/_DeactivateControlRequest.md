---
ns: PAD
aliases: ["_DELETE_INPUT_REQUEST"]
confidence: rage.tools iter2-medium
---
## _DEACTIVATE_CONTROL_REQUEST

```c
// 0xB02B860C01D73770
BOOL _DEACTIVATE_CONTROL_REQUEST(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BC9180",
 "calls": 1107,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(handle)->bool: under input lock 14ab77b98 validates the handle like _DOES_CONTROL_REQUEST_EXIST and removes it from layer slot 14ab78818[slot*0x60]; handle comes from _ADD_CONTROL_REQUEST. REMOVE barred by window CREATE_GROUP..DELETE_PED"
}
```
