---
ns: PLAYER
aliases: ["_GET_PLAYER_AUDIO_STATE"]
confidence: rage.tools iter2-medium
---
## _GET_PLAYER_DEATH_TYPE

```c
// 0x16DB948F087643BE
int _GET_PLAYER_DEATH_TYPE();
```

## Return value

## Research
```json
{
 "rva": "0x04BF47C0",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns global 14aac1a90, written only by a death/damage event handler (1426de510): 4 if killer is a vehicle, 1 for weapon 0x4C9EF866, 2/3 from flags, else 0. shared.cs switches 0..4 to five wasted stingers. Window ok, player inferred."
}
```
