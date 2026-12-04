---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_POINT_CHARACTER_VOICE

```c
// 0xA8EB713BC9EADFD5
void _SET_PLAYER_ACTION_POINT_CHARACTER_VOICE(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045073A0",
 "calls": 277,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on the interaction group a nonzero hash queues command 0x146625c90; scripts pass the same per-character hash they give 0x095E (\"san4san\", \"cellphone\") right after group registration; voice role guessed. Sorts Appearance<X<ContextName"
}
```
