---
ns: PED
aliases: ["_GET_LOCAL_PLAYER_IS_IGNORED_BY_ENTITY"]
confidence: rage.tools estimate low
---
## _GET_LOCAL_PLAYER_IGNORED_BY_ENTITY

```c
// 0x70F28D9770A7C5A7
int _GET_LOCAL_PLAYER_IGNORED_BY_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FFC00",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: perception component 0x40 (144ef6280) bit 31 of +0x2c (else +0xb8), the bit 0x4B82B05DFBDE3A99(entity,flags) writes; scripts call that setter when this reads != 1. Twin noun unsettled; among _GET_LOCAL_PLAYER_* labels, window ..GET_NUM_*."
}
```
