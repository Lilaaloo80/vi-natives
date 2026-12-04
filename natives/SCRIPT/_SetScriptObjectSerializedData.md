---
ns: SCRIPT
aliases: ["_SET_SCRIPT_OBJECT_DATA", "_SET_SERIALIZED_SCRIPT_OBJECT_DATA"]
confidence: rage.tools r1-medium
---
## _SET_SCRIPT_OBJECT_SERIALIZED_DATA

```c
// 0xA639BE0BAF3CDDB1
void _SET_SCRIPT_OBJECT_SERIALIZED_DATA(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C15F70",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Copies a serialized script object's payload (size +8, data +0x28) into a global buffer; sole call passes _SERIALIZE_SCRIPT_OBJECT(...). SET_SERIALIZED sorted after _SET_SCRIPT_SEARCH_RANGE; new name fits GfxDrawOrder<X<SearchRange."
}
```
