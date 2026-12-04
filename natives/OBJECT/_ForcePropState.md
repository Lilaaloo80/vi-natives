---
ns: OBJECT
aliases: ["_FORCE_DYNAMIC_ENTITY_STATE"]
confidence: rage.tools iter2-medium
---
## _FORCE_PROP_STATE

```c
// 0x3C83482294263CEA
void _FORCE_PROP_STATE(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C13110",
 "calls": 143,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(entity, hash) -> prop-state comp (144c1cb30, slot 14abbf41b): sets dirty bit 8 at +0x298 and stores the state hash (resolved via set map 1492ab2d8) at +0x238; scripts pass Hash(\"empty\")/(\"none\") after 0x765B, before 0x78CF."
}
```
