---
ns: STREAMING
aliases: ["_CLEAR_HANDOFF_FLAG_A"]
confidence: rage.tools estimate low
---
## _CLEAR_HALT_END

```c
// 0x92EB55352A36EB37
void _CLEAR_HALT_END();
```

## Research
```json
{
 "rva": "0x0445CBB0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: long switch active: clears flag 0x100 of 1476d4a90 (mapped from new script flag 0x1000000), which blocks leaving switch state 16; called at switch end after LOAD_SCENE_STOP and anim scene start; noun END guessed, sorts Descent..MultiFirstpart"
}
```
