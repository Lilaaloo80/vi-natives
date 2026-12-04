---
ns: PLAYER
aliases: ["UNREGISTER_PLAYER_CALLBACK", "_UNMARK_ACTIVE_ITEM"]
confidence: rage.tools estimate low
---
## _UNMARK_ACTIVE_MODEL

```c
// 0x5FA7F3EA1E9AB816
void _UNMARK_ACTIVE_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450A540",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: removes a 64-bit key from the open-addressed set 0x1478b2280. story000 keeps Dictionary<model,int> ref counts: adds call stub 0xCE0D, the last release calls this. Key type is the model type. Window UnlockS..UnmarkEntity."
}
```
