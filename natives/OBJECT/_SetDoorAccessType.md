---
ns: OBJECT
aliases: ["_SET_DOOR_AUDIO_HASH"]
confidence: rage.tools estimate low
---
## _SET_DOOR_ACCESS_TYPE

```c
// 0x0D3F1ADC72DBF7CB
void _SET_DOOR_ACCESS_TYPE(Any p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD6CB0",
 "calls": 38,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: door id -> record; hash via map 0x147c22950 -> def index in table 0x147c22938 stored at +0x105 (read back by _GET_DOOR_ENTITY_GROUP); gangexecution picks 0x14EED74B locked / 0xB2B8414B unlocked. Noun guessed."
}
```
