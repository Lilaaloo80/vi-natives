---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_BEHAVIOUR_OVERRIDE_BIT_1"]
confidence: rage.tools estimate low
---
## _CLEAR_PLAYER_BEHAVIOUR_OVERRIDE_CONTROL

```c
// 0x2B3D885A120B181C
void _CLEAR_PLAYER_BEHAVIOUR_OVERRIDE_CONTROL();
```

## Research
```json
{
 "rva": "0x044FD5F0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: same record byte +5 &= ~0x02; billionairefun picks it over 0xCC6B on a script flag, then clears 0x54A7 masks 1/2/4. No setter of bit 0x02 found among natives; noun guessed."
}
```
