---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_KIND_BLOCKED

```c
// 0x35C0E668B47569B5
void _SET_PLAYER_ACTION_PROMPT_KIND_BLOCKED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04507760",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: sets bit index in the interaction-library bitset (0x14a9b3e18 +0x1adc); exact twin 0xFD49 clears the same bit. Callers pass 0,1,2, once beside config flag 519. Noun guessed; rva between KEY_RHYTHM_PARAMS and LABEL_TEXT."
}
```
