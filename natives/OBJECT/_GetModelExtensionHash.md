---
ns: OBJECT
confidence: rage.tools estimate low
---
## _GET_MODEL_EXTENSION_HASH

```c
// 0xAA9383B0DA81FB6C
int _GET_MODEL_EXTENSION_HASH(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13670",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1; object ref -> archetype (+0x10) extension of type 0x14aae388c, int at +8, 0 when none; scripts compare with a hash and call _SET_MAP_ENTITY_FLAG(ref,hash,1) when different. Sorts _GET_MOBILE_PHONE_STATE_FOR_PED < x < GET_NETWORK_TIME_ACCURATE."
}
```
