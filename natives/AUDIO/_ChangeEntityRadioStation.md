---
ns: AUDIO
aliases: ["_CHANGE_ENTITY_AUDIO_MIX_GROUP"]
confidence: rage.tools iter2-medium
---
## _CHANGE_ENTITY_RADIO_STATION

```c
// 0xBB4785FF35F169D8
BOOL _CHANGE_ENTITY_RADIO_STATION(Entity p0, Hash p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04BF27C0",
 "calls": 28,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Resolves a type-0x36 object (radio struct f_10), picks a station from it via the radio manager (1407af4e0/142432680) and pushes it on the emitter's station stack (14173bdc0, +0x18/+0x290); scripts then _TURN_ENTITY_RADIO_ON. Not a mix group."
}
```
