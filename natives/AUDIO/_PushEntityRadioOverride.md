---
ns: AUDIO
aliases: ["_PUSH_ENTITY_AUDIO_SETTINGS"]
confidence: rage.tools iter1-medium
---
## _PUSH_ENTITY_RADIO_OVERRIDE

```c
// 0x334FA1E99A0A0520
BOOL _PUSH_ENTITY_RADIO_OVERRIDE(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF73E0",
 "calls": 168,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04BF73E0/0x01976EC0 (3/1): resolves entity, parses radio settings struct (0x141976f80: station/genre/tracklist/6 flags) and applies to emitter (0x141976f50/0x04C05810); 168 calls on vehicles/props; pairs with _REMOVE_ENTITY_RADIO_OVERRIDE, not PREPARE_SOUND."
}
```
