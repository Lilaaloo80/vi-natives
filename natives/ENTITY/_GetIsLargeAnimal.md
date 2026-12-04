---
ns: ENTITY
confidence: rage.tools estimate low
---
## _GET_IS_LARGE_ANIMAL

```c
// 0xCE42637BF7010096
BOOL _GET_IS_LARGE_ANIMAL(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B310",
 "calls": 10,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped (type 3) -> 144fab120 component int +0xec == 0 (an index into the +0x1a0 type table, as _GET_IS_BIRD's helper uses). Scripts call it after GET_IS_ANIMAL beside PREDATOR/DANGEROUS/CROCODILIAN; window GetIsDangerousAnimal..GetIsPickedUp."
}
```
