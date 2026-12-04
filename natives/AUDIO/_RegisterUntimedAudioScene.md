---
ns: AUDIO
aliases: ["_REMOVE_AUDIO_HASH_REQUEST"]
confidence: rage.tools estimate low
---
## _REGISTER_UNTIMED_AUDIO_SCENE

```c
// 0x5BAB380BB336F715
void _REGISTER_UNTIMED_AUDIO_SCENE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF7C50",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: under lock 147eff128 adds {hash, -1 ms, -13} (0xC76D's untimed defaults) with count 1 to the 30-slot pending list 147efeebc, or bumps an existing count; its hash 0x84623C41 is stopped by 0xD103 17x; sorts 0xC76D < x < 0xBF1F"
}
```
