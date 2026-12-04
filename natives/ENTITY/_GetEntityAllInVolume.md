---
ns: ENTITY
aliases: ["_GET_ENTITIES_IN_VOLUME"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_ENTITY_ALL_IN_VOLUME

```c
// 0xD0BFF476779E8E5E
int _GET_ENTITY_ALL_IN_VOLUME(Volume volume, ItemSet itemset, int entityType);
```

## Parameters
* **volume**:
* **itemset**:
* **entityType**:

## Return value

## Research
```json
{
 "rva": "0x03C09780",
 "calls": 120,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Same engine as GET_MATCHING_ENTITIES: fills itemset with entities in the volume, filtered by type 1..3, returns the count. Guide name _GET_ENTITIES_IN_VOLUME sorts before GET_ENTITY_ALBEDO, so the noun is forced into the window. [RDR2 same native: _GET_ENTITIES_IN_VOLUME] [RDR2 same native: _GET_ENTITIES_IN_VOLUME] [RD"
}
```
