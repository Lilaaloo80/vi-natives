---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_BEHAVIOUR_OVERRIDE_BIT_2"]
confidence: rage.tools estimate low
---
## _CLEAR_PLAYER_BEHAVIOUR_OVERRIDE_CAMERA

```c
// 0xCC6B9B7C4603EBF7
void _CLEAR_PLAYER_BEHAVIOUR_OVERRIDE_CAMERA();
```

## Research
```json
{
 "rva": "0x044FD5B0",
 "calls": 7,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: local player info +0x10A0 record +0x46D0, byte +5 &= ~0x04, the bit 0x6BE7 sets; ecogroupfinale calls it with 0xEB7F at script-cam teardown. Twin of _SET_PLAYER_BEHAVIOUR_OVERRIDE_CAMERA."
}
```
