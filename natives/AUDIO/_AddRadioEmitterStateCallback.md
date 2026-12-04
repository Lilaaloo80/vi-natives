---
ns: AUDIO
aliases: ["_ADD_RADIO_EMITTER_STOPPED_CALLBACK"]
confidence: rage.tools estimate low
---
## _ADD_RADIO_EMITTER_STATE_CALLBACK

```c
// 0x11D6D35159CBF789
int _ADD_RADIO_EMITTER_STATE_CALLBACK(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF0BB0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: 141c2efb0(entity, type 4, delegate) on the entity radio emitter; handle freed by _REMOVE_RADIO_CALLBACK. Type 4 event unknown; gamemodes routes it like type 3 (on/off). First of three by address, so sorts before TOGGLE < TUNE"
}
```
