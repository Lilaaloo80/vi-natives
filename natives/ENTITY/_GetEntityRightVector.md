---
ns: ENTITY
aliases: ["_GET_ENTITY_FORWARD_VECTOR_YX"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_ENTITY_RIGHT_VECTOR

```c
// 0x7704EFEB6CA5CF55
Vector3 _GET_ENTITY_RIGHT_VECTOR(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0A6D0",
 "calls": 156,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "145dab110 normalises matrix row +0x40 of the fwEntity (a row beside the one GET_ENTITY_FORWARD_VECTOR reads). Scripts add it and GET_ENTITY_FORWARD_VECTOR each scaled to entity coords as a side offset. [RDR2 same native: _GET_ENTITY_FORWARD_VECTOR_YX] [RDR2 same native: _GET_ENTITY_FORWARD_VECTOR_YX] [RDR2 same native:"
}
```
