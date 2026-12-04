---
ns: AUDIO
aliases: ["_TRY_START_AUDIO_EVENT_BY_HASH", "_TRY_TURN_RADIO_OFF_BY_HASH"]
confidence: rage.tools iter2-medium
---
## _TURN_AMBIENT_EMITTER_RADIO_OFF

```c
// 0xAAF5D19F69153025
BOOL _TURN_AMBIENT_EMITTER_RADIO_OFF(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BFA490",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Store-0 emitter by hash (as 0x0D4C/0x9C96/0xC7AD); pushes kind 2 onto its on/off stack via SharedBy8, the value _TURN_ENTITY_RADIO_OFF pushes; returns found. Called after the 2000 ms 0x9C96 fade. Twin of 0xAAC8; TryGetPerscharHash<x<TurnEntity."
}
```
