---
ns: MISC
aliases: ["_REGISTER_TAGGED_AREA_ALLOWANCE_FOR_GROUP", "_REGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_GROUP"]
confidence: rage.tools iter2-medium
---
## _REGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ENTITY_TAG

```c
// 0x9347F6ECD4C10884
void _REGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ENTITY_TAG(Hash p0, Hash p1, float p2, Hash p3, float p4, float p5, float p6);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:

## Research
```json
{
 "rva": "0x03C1A240",
 "calls": 687,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "143c1dea0: system 0x9c gets {requester, tag, trigger, floats}; tag is an _ADD_ENTITY_TAG hash (player, coyote, rosebud...), trigger the hash set by _SET_SCRIPT_AREA_EVENT_TRIGGER. Tag twin of ..._FOR_ENTITY (0x73AF), sorts just before it"
}
```
