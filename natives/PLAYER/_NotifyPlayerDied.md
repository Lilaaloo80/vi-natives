---
ns: PLAYER
aliases: ["_NOTIFY_LAW_REPORTS_PLAYER_DIED"]
confidence: rage.tools iter2-medium
---
## _NOTIFY_PLAYER_DIED

```c
// 0x6E1B592683AFCE7D
void _NOTIFY_PLAYER_DIED();
```

## Research
```json
{
 "rva": "0x04BF6E50",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Twin of _NOTIFY_PLAYER_ARRESTED (its exec neighbour): posts game event 0xDBDD3597 then 142437860(1,0,-1) resets the law-report timer 14a9fbdb4 and flushes the report queue; sole call right after _SET_PLAYER_STATE_DEAD; Arrested < Died < OVERRIDE"
}
```
