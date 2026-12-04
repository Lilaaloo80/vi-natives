---
ns: PLAYER
confidence: rage.tools estimate low
---
## _TOGGLE_GAME_MODE_STATE

```c
// 0x644F42ECD6C19481
void _TOGGLE_GAME_MODE_STATE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045094E0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes byte +0x17a of singleton 0x147b943c8 (read by 0x81CF); on true saves global 0x148528166 to +0x17b and sets it, on false restores unless saved; gamemodes toggles beside lights/postfx and a 1.0 scale."
}
```
