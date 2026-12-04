---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _TAG_GET_NODE_DATA

```c
// 0xA84D8DCE8C50DBB3
BOOL _TAG_GET_NODE_DATA(Hash p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04466C30",
 "calls": 4309,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: (tag,scope,&out) looks the tag up in typed table +0x150 (lookup 141adaca0, also tried by _TAG_GET_TRANSFORM), copies the 48-byte position+heading record, returns found. Tags used only positionally. Noun from window NAME_OF_ENTITY..NON_ENTITY_RESOURCE."
}
```
