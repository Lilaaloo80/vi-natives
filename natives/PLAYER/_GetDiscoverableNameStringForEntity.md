---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _GET_DISCOVERABLE_NAME_STRING_FOR_ENTITY

```c
// 0x08B4C7DCDAD55422
const char* _GET_DISCOVERABLE_NAME_STRING_FOR_ENTITY(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C1ADC0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "143c1bec0 resolves the entity and asks the discoverable manager 14161fd90 (142846170) to build its name string, returned as a script string (1417593b0), else null; gamemodes passes it with a localized name to a display helper."
}
```
