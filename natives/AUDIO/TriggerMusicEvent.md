---
ns: AUDIO
aliases: ["_TRIGGER_MUSIC_EVENT_WITH_HASH", "_TRIGGER_MUSIC_EVENT"]
confidence: rage.tools iter1-official
---
## TRIGGER_MUSIC_EVENT

```c
// 0x4B2BD70BFA29E6A0
BOOL TRIGGER_MUSIC_EVENT(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BFA2B0",
 "calls": 2149,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04BFA2B0->0x144bfb840 looks up Hash in music manager 0x14ab73228+0x130 via 0x145469660 (shared with official PREPARE_MUSIC_EVENT & CANCEL_MUSIC_EVENT, both Hash in GTA VI) and triggers it; 1/1 cells, 2149 calls; matches GTA5/RDR3 AUDIO::TRIGGER_MUSIC_EVENT in window. [RDR2 same native: _TRIGGER_MUSIC_EVENT_WITH_HASH]"
}
```
