---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_ICON

```c
// 0xD05CADA973CF184D
void _SET_PLAYER_ACTION_ICON(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045071A0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: for a nonzero hash queues command 0x146625bd0 {hash,2} on the class-0xD5CBB7E8 action (same queue as the PROMPT setters); scripts pass 0xE2E8B6DD/0x35F799B4 last in setup. Between DISPLAY_INDEX and LABEL_FOR_HASH."
}
```
