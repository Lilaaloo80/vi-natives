---
ns: SCRIPT
aliases: ["_GET_ENTITIES_OF_ROBBERY_ITEM"]
confidence: rage.tools estimate low
---
## _GET_ENTITY_FIXTURE_CONTENTS

```c
// 0x9F6BE602193BA61B
void _GET_ENTITY_FIXTURE_CONTENTS(Hash p0, int p1, int p2, Entity p3, Any* p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x04468DD0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: same (site,kind,index,entity) fixture lookup 1417ac740 as _GET_ENTITY_FIXTURE_TRANSFORM, checks component 0x10, gathers lists +0xf8/+0x108 into a script array; script reads elements' item hash f_0 and count f_C. Not entities. Sorts before TRANSFORM."
}
```
