---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_PROCESS_HASH

```c
// 0x0F8559501E73048A
void _SET_PLAYER_ACTION_PROMPT_PROCESS_HASH(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507910",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: a nonzero hash queues command 0x146625b10 {hash} on the action; one story call picks the hash by _GET_PARTNER_PLAYER_CHARACTER_HASH. Meaning unknown; window forces PromptPri<X<PromptProf."
}
```
