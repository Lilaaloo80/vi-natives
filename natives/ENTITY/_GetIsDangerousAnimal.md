---
ns: ENTITY
confidence: rage.tools estimate low
---
## _GET_IS_DANGEROUS_ANIMAL

```c
// 0x78CFC908AAEA8DE0
BOOL _GET_IS_DANGEROUS_ANIMAL(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B2B0",
 "calls": 16,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped (type 3) animal comp +0x1a0 species hash in a 4-hash set (unresolved). story000 ORs it with GET_IS_PREDATOR, CE42, 386E as a threat test; dirtycop accepts humans or this. Dog also fits; sorts _GET_IS_CROCODILIAN.._GET_IS_LARGE_ANIMAL."
}
```
