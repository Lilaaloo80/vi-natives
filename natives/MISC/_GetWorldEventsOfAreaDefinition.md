---
ns: MISC
aliases: ["_GET_TAGS_OF_AREA_DEFINITION"]
confidence: rage.tools estimate low
---
## _GET_WORLD_EVENTS_OF_AREA_DEFINITION

```c
// 0x85225889AB617288
int _GET_WORLD_EVENTS_OF_AREA_DEFINITION(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C19BA0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ext-0x69 lookup (class 0x5D7AD67A), copies its u32 list (+0x40, count +0x3c) to a script array, returns count; input is a location attribute hash, and shared.cs passes each item to _CLEAR_FORCED_EVENT. After GET_SCRIPT_AREAS_ENTITY_IS_IN"
}
```
