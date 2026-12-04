---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_WANTED_RESPONSE_MODE

```c
// 0x701688175A848643
void _SET_WANTED_RESPONSE_MODE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD8C60",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores int into global 0x148efe7d8. shared.cs incident state machine sets 3/4/5 by player distance from the incident (0..6 elsewhere) and caches the last value. Sorts before _SET_WORLD_HASH_REMAP; noun guessed."
}
```
