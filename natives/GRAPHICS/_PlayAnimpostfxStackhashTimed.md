---
ns: GRAPHICS
aliases: ["_PLAY_POSTFX"]
confidence: rage.tools iter1-high
---
## _PLAY_ANIMPOSTFX_STACKHASH_TIMED

```c
// 0x5EB9148687FC9B77
void _PLAY_ANIMPOSTFX_STACKHASH_TIMED(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C0FC30",
 "calls": 57,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C0FC30->0x03C2AC70: calls 0x140b2cb00(hash, 0x14, duration, 1.0f, 0), exact timed twin of 0x03C0FC80 (_PLAY_ANIMPOSTFX_STACKHASH with duration=0); 57 calls ('bullettime', 'player_healthlow'). Fixes window violation in PLACE_ENTITY..PLAY_BINK_MOVIE."
}
```
