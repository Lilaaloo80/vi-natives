---
ns: MISC
aliases: ["TIMERA", "_TELEMETRY_CONTEXT_GET_FLAGS"]
confidence: rage.tools iter2-medium
---
## _TELEMETRY_CONTEXT_GET_SCRIPT_FLAGS

```c
// 0x2538D1A96F333EA8
int _TELEMETRY_CONTEXT_GET_SCRIPT_FLAGS();
```

## Return value

## Research
```json
{
 "rva": "0x044CAAA0",
 "calls": 183,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns int at session object +0x1c0 (0 if absent), the field _TELEMETRY_SET_SCRIPT_FLAGS writes; 183 sites F307(this()|2). Shares SCRIPT_FLAGS noun; sorts CHAPTER_COMPLETE..CREATE_UNIQUE_ID."
}
```
