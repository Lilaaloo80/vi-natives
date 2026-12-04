---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _TAG_GET_NON_ENTITY_RESOURCE

```c
// 0x9490C558468C28BD
int _TAG_GET_NON_ENTITY_RESOURCE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04466C90",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: tag registry 142a035e0 resolves the tag record and reads a u32 from map +0x130d0/+0x130d8; script removes a positive result with 0xAD5D (listener remove broadcast) before _TAG_DELETE. Between _TAG_GET_NODE_DATA and _TAG_GET_OR_ADD_ANIMAL"
}
```
