---
ns: AUDIO
aliases: ["_TRY_STOP_AUDIO_EVENT_BY_HASH", "_TRY_TURN_RADIO_ON_BY_HASH"]
confidence: rage.tools iter2-medium
---
## _TURN_AMBIENT_EMITTER_RADIO_ON

```c
// 0xAAC8A97B64B0F9E2
BOOL _TURN_AMBIENT_EMITTER_RADIO_ON(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BFA4F0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Identical to 0xAAF5 but pushes kind 1, as _TURN_ENTITY_RADIO_ON; clublaunchparty calls it on the same hash in the opposite branch; returns whether the store-0 emitter was found. Sorts between _TURN_AMBIENT_EMITTER_RADIO_OFF and _TURN_ENTITY_RADIO_OFF."
}
```
