---
ns: AUDIO
confidence: rage.tools estimate low
---
## _SET_SCRIPT_AUDIO_MODE

```c
// 0x9AAB62BB8D2F5ADE
void _SET_SCRIPT_AUDIO_MODE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF9330",
 "calls": 30,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: when the calling script has an audio slot, writes the int to global 14a9fbdcc, which _NOTIFY_PLAYER_ARRESTED tests for 3; missions pass 3 at start, 2 mid-mission, 0 at cleanup. Meaning of the mode unread."
}
```
