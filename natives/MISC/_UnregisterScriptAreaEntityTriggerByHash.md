---
ns: MISC
aliases: ["_UNREGISTER_SCRIPT_AREA_ENTITY_TRIGGER"]
confidence: rage.tools iter2-high
---
## _UNREGISTER_SCRIPT_AREA_ENTITY_TRIGGER_BY_HASH

```c
// 0x3354F168955D6D0C
void _UNREGISTER_SCRIPT_AREA_ENTITY_TRIGGER_BY_HASH(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1A980",
 "calls": 1275,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Builds {current script, owner, hash} and calls the trigger queue in remove mode 0; _UNREGISTER_SCRIPT_AREA_ENTITY_TRIGGERS uses mode 1 with owner only. Scripts pass the (owner, hash) given to 0x3416 _REGISTER_SCRIPT_AREA_ENTITY_TRIGGER."
}
```
