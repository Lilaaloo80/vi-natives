---
ns: PERSCHAR
aliases: ["_RESET_PERSCHAR_FOR_HASH"]
confidence: rage.tools iter1-medium
---
## _RESET_PERSCHAR_FOR_RESPAWN

```c
// 0x0AAD7B58C8BA092A
void _RESET_PERSCHAR_FOR_RESPAWN(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD5280",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04BD5280->FUN_144be42f0 (FUN_141110f60, looped by _RESET_PERSCHAR_GROUP) resets live perschar instance or table record +0x158 (zeroes +0x18). Called right after _RESET_PERSCHAR_SCHEDULE (0x04BD53C0) in conveniencestoregator/drivethrumeltdown."
}
```
