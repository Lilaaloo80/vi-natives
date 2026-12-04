---
ns: HUD
confidence: rage.tools iter2-medium
---
## _GET_STORED_MESSAGE_COUNT

```c
// 0xF5680C120E9A5A0A
int _GET_STORED_MESSAGE_COUNT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BF610",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Returns per-type counter +8+4*type of the 100-entry text message ring 0x149e24dc8 (types 0 and 5 raw, others plus type 5's); gamemodes clamps a range with it before _GET_STORED_MESSAGES. Sorts before _GET_STORED_MESSAGES."
}
```
