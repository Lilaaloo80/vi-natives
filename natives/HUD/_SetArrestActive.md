---
ns: HUD
aliases: ["_SET_ATMOSPHERE_AUDIO_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_ARREST_ACTIVE

```c
// 0x803612909A30AB6B
void _SET_ARREST_ACTIVE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF8490",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: byte +0x3132 of audio/music manager 14ab73228 (siblings +0x3131 48AD, +0x3130 F3A4); the law HUD mirrors databinding bool 0x80453771 into it (1 with a 600 int, 0 on reset). Sorts SET_ANIM_RATE < x < _SET_ARREST_UI_ENABLED."
}
```
