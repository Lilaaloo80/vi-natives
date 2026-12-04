---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SETUP_INTERACTION_PARAMETERS

```c
// 0xF48DDC9DEA4ABEAA
void _SETUP_INTERACTION_PARAMETERS(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045090B0",
 "calls": 51,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: resolves the class-0xD5CBB7E8 action and copies a 3-field struct (float f_0 = 2.0/8.0, int, text at +0x10 into an owned string) into +0x200..+0x228, setting +0x228; called after _REQUEST_INTERACTION_PRIORITY. Window SetWantedLevelDifficulty<X<Simulate"
}
```
