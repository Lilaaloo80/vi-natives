---
ns: STREAMING
aliases: ["_CLEAR_HALT_ALT_PLAYER_SWITCH_STAGE"]
confidence: rage.tools iter2-medium
---
## _CLEAR_HALT_AFTER_MULTI_SWITCH_LOAD

```c
// 0x05E8F916B13E5B9F
void _CLEAR_HALT_AFTER_MULTI_SWITCH_LOAD();
```

## Research
```json
{
 "rva": "0x0445CB30",
 "calls": 19,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "If a switch is in progress and the multi-switch manager (1476d4c38) is active, clears bit 0x4 of its halt flags 1476d4c40; antiquegive calls it after _IS_SWITCH_LOADING_COMPLETE (which needs that bit set). Sorts before _CLEAR_HALT_ASCENT."
}
```
