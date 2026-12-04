---
ns: EVENT
aliases: ["_GENERATE_SCRIPT_EVENT"]
confidence: rage.tools estimate low
---
## _FIRE_GAME_EVENT_WITH_PARAMS

```c
// 0x17B3E5EBDB922FB6
void _FIRE_GAME_EVENT_WITH_PARAMS(Hash p0, int p1, Entity p2, Any p3, int p4, Any* p5, int p6, BOOL p7, BOOL p8, Entity p9, int p10);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **p8**:
* **p9**:
* **p10**:

## Research
```json
{
 "rva": "0x044BE350",
 "calls": 9,
 "arg_cells": 13,
 "return_cells": 0,
 "evidence": "LOW: generic form of 141ab0880 (record built from template 0x148568700, id from counter on 0x14a922f98, posted by 140bb9650); scripts pass a type hash (Hash(\"story\"), 0xDAE70AD1), _GET_SCRIPT_THREAD_GUID and an int array. Verb kept from prior readings."
}
```
