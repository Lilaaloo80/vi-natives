---
ns: AUDIO
aliases: ["_CHANGE_AUDIO_OBJECT_STATE"]
confidence: rage.tools r1-medium
---
## _CHANGE_AMBIENT_EMITTER_RADIO_STATION

```c
// 0xF5FA75CD1DB37E7D
BOOL _CHANGE_AMBIENT_EMITTER_RADIO_STATION(int p0, int audioHash, BOOL toggle);
```

## Parameters
* **p0**:
* **audioHash**:
* **toggle**:

## Return value

## Research
```json
{
 "rva": "0x04BF2760",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Resolves arg0 in store 0 like the ambient-emitter radio family (C7AD, AAC8, 9C96), arg1 as a type-0x36 game object picked to a station by 1407af4e0, sends msg 8 with the bool. Emitter twin of BB47 _CHANGE_ENTITY_RADIO_STATION; fits window."
}
```
