---
ns: MISC
aliases: ["_GET_OWNED_ESTATES_FOR_CHARACTER"]
confidence: rage.tools iter2-medium
---
## _GET_OWNED_ESTATE_HASHES_FOR_CHARACTER

```c
// 0xAEC2F0891F05374F
Any _GET_OWNED_ESTATE_HASHES_FOR_CHARACTER(int p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0445E570",
 "calls": 16,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(kind&0x1F, character or 0, bool) -> hash array via the owned-estate filler 1415b2b10; scripts pass kind 1 and feed each hash to _GET_PROPERTY_INFO. HASHES/LOTS twin of 8CAF like _GET_REAL_ESTATE_HASHES/_LOTS; sorts before it"
}
```
