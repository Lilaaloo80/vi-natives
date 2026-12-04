---
ns: TASK
aliases: ["_GET_SCENARIO_ITEM_HASH"]
confidence: rage.tools iter2-medium
---
## _GET_SCENARIO_OVERRIDE_HASH

```c
// 0xAFE15833077E8610
Hash _GET_SCENARIO_OVERRIDE_HASH(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445ED80",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Point's type-11 extension record +0x10, 0 if absent; gamemodes uses it instead of _GET_SCENARIO_POINT_ATTACHED_MODEL_SET when non-zero (override). Same record as 0x19D2 (rotation). Sorts BLOCKING_AREA < x < POINT_ARRAY; noun inferred."
}
```
