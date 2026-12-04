---
ns: ENTITY
confidence: rage.tools estimate low
---
## _GET_IS_CROCODILIAN

```c
// 0x386EFFA38B75F0DE
BOOL _GET_IS_CROCODILIAN(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B250",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped (type 3) -> animal component +0x1a0 species hash == 0xDBB420EB (one species, undecoded). story000 ORs it with GET_IS_PREDATOR/_GET_IS_DANGEROUS_ANIMAL/_GET_IS_LARGE_ANIMAL as a threat test; species is a guess."
}
```
