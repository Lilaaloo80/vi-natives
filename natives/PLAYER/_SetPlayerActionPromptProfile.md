---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_PROFILE

```c
// 0xD27A4E61E75152D3
void _SET_PLAYER_ACTION_PROMPT_PROFILE(int p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507960",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: queues command 0x146625a80 holding a 64-bit value when nonzero; scripts pass undecoded 64-bit hashes (0x8B4A24729672815F...) per option after _REGISTER_INTERACTION_ON_TRIGGERED. Noun guessed."
}
```
