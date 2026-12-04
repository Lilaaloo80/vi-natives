---
ns: TASK
confidence: rage.tools exe-ghidra-medium
---
## _GET_ATTACHED_ENTITY_ID_OF_SCENARIO_POINT

```c
// 0x48F99BB6E9DD9D4D
unsigned int _GET_ATTACHED_ENTITY_ID_OF_SCENARIO_POINT(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445DB00",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(point) -> int: resolves the scenario point (14074a300, as DOES_SCENARIO_POINT_EXIST), returns +0x7c when flag +0x73 bit 0x40 is set, else 0; scripts turn the id into an entity with 0x73F8039A and DOES_ENTITY_EXIST"
}
```
