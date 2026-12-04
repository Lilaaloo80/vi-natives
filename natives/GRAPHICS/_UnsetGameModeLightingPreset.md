---
ns: GRAPHICS
aliases: ["UI3DSCENE_CLEAR_PATCHED_DATA", "_UNSET_LIGHTING_OVERRIDES"]
confidence: rage.tools estimate low
---
## _UNSET_GAME_MODE_LIGHTING_PRESET

```c
// 0x7FD1CCEAE434BF6D
void _UNSET_GAME_MODE_LIGHTING_PRESET();
```

## Research
```json
{
 "rva": "0x03C17D40",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: (): 143c21ca0 clears list 1499a3008 (filled by 0xA23F) and, when feature 0x3e1bafe6 is on, flushes a pending lights pool; script calls it in the else branch of 0xA23F and on cleanup before DISABLE_LODLIGHTS(0). Sorts after _UNSET_CARRIABLE."
}
```
