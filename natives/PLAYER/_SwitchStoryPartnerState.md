---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SWITCH_STORY_PARTNER_STATE

```c
// 0xC6BE24CDE9C138D4
void _SWITCH_STORY_PARTNER_STATE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04509490",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: accepts 1..4 only and pushes an event object carrying the value into the queue 0x148568a78; sole story000 call picks 1..4 in a switch beside _GET_PARTNER_PLAYER_CHARACTER_HASH. Noun guessed."
}
```
