---
ns: AUDIO
confidence: rage.tools iter2-medium
---
## _PUSH_LOCAL_PLAYER_RADIO_OVERRIDE

```c
// 0x9204CFC4E4C4BC4B
BOOL _PUSH_LOCAL_PLAYER_RADIO_OVERRIDE(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF74B0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Applies the radio settings struct (1414e4fc0) to the local player's own emitter from the radio map keyed by the local player (the emitter whose +0x3D7 _GET_LOCAL_PLAYER_RADIO_IS_ON reads); scripts pick a genre per player character, then SET_AUDIO_FLAG(4)."
}
```
