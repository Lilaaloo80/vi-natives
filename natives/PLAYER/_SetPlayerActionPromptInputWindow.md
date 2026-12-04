---
ns: PLAYER
aliases: ["_SET_PLAYER_ACTION_PROMPT_IS_HOLD_MODE"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_INPUT_WINDOW

```c
// 0xF634C00BC3BB6355
void _SET_PLAYER_ACTION_PROMPT_INPUT_WINDOW(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045075A0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: requests input mode 0x9AE074FF on the action and queues the one-int form of command 0x146625c00 (0x500B/0x5A42 family); scripts pass 500, 2500 or 5000 ms right after creating the interaction. Noun guessed"
}
```
