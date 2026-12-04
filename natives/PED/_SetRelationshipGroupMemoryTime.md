---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _SET_RELATIONSHIP_GROUP_MEMORY_TIME

```c
// 0x33850F3023300CD0
void _SET_RELATIONSHIP_GROUP_MEMORY_TIME(Hash group, float time);
```

## Parameters
* **group**:
* **time**:

## Research
```json
{
 "rva": "0x04BDB510",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Finds the relationship group by hash in the table SET_RELATIONSHIP_GROUP_AFFECTS_WANTED_LEVEL uses and stores the float in it. Scripts pass 28800.0 or 60000.0 right after SET_RELATIONSHIP_GROUP_AFFECTS_WANTED_LEVEL."
}
```
