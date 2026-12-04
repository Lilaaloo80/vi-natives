---
ns: MISC
aliases: ["_GET_AREA_DATA_AS_STRUCT"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_AREA_DATA_CUSTOM_STRUCT

```c
// 0xDFE36C8616E5495D
BOOL _GET_AREA_DATA_CUSTOM_STRUCT(int area, int key, Any* outStruct);
```

## Parameters
* **area**:
* **key**:
* **outStruct**:

## Return value

## Research
```json
{
 "rva": "0x03C19270",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Area key/value extension 0x9b like _GET_AREA_DATA_*: dispatches on the script struct's type hash and copies a typed record value into it (e.g. BasketballHoop); returns found."
}
```
