---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TELEMETRY_SET_SCRIPT_FLAGS

```c
// 0xF307B174AC56920D
void _TELEMETRY_SET_SCRIPT_FLAGS(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CAF70",
 "calls": 183,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Writes telemetry context +0x1C0 when changed (same notify as SET_CHAPTER +0x1C8 / SET_GAME_MODE +0x170); +0x1C0 is what _TELEMETRY_CONTEXT_GET_FLAGS reads, scripts call it with GET_FLAGS()|2; must sort after SET_GAME_MODE"
}
```
