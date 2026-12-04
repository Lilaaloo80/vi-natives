---
ns: ENTITY
aliases: ["REGISTER_SCRIPT_EVENT_HANDLER", "_REGISTER_ENTITY_GUID"]
confidence: rage.tools estimate low
---
## _REGISTER_ENTITY_VISUAL_STATE_MODEL

```c
// 0x3FB8B0D662E10230
void _REGISTER_ENTITY_VISUAL_STATE_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C10410",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: inserts 64-bit key into set 0x147663bf8 under entity render lock 0x147663cc0; _UPDATE_VISUAL_STATE_ON_ENTITY applies state to attached children whose archetype +0x60 hash is in it; warehouse script passes 64-bit hashes"
}
```
