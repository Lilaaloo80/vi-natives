---
ns: MISC
confidence: rage.tools iter1-medium
---
## _SET_INSTANCE_STATE

```c
// 0xDC187D6CAD049810
void _SET_INSTANCE_STATE(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8FFC0",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A8FFC0 (2/0): 0x14173cd90 validates handle in pool 0x14a922ec8 and updates record+0x00 state: 0->1 triggers GUID content load in map 0x14a922c08, 2 queues removal. gamemodes.cs passes 1/2 around item callbacks; ends _SET_INSTANCE_* cluster."
}
```
