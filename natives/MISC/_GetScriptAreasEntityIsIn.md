---
ns: MISC
aliases: ["_GET_SCRIPT_AREAS_WITH_TAG_FOR_ENTITY"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_SCRIPT_AREAS_ENTITY_IS_IN

```c
// 0xD33A36F05720C2D7
void _GET_SCRIPT_AREAS_ENTITY_IS_IN(int instance, Entity p1, Hash tag, Any* outAreas);
```

## Parameters
* **instance**:
* **p1**:
* **tag**:
* **outAreas**:

## Research
```json
{
 "rva": "0x03C19B40",
 "calls": 10,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "143c1e640: resolves entity, looks up its record keyed by (p0, current script), walks its area list (+0x88) and collects up to 64 area ids whose tag list holds the hash; scripts use it as the entity form of PLAYER._GET_SCRIPT_AREAS_PLAYER_IS_IN(Hash(\"shop\"), &out)."
}
```
