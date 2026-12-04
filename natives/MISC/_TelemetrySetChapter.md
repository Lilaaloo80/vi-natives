---
ns: MISC
aliases: ["_TELEMETRY_SET_HASH"]
confidence: rage.tools exe-ghidra-medium
---
## _TELEMETRY_SET_CHAPTER

```c
// 0xB925DED879B99E58
void _TELEMETRY_SET_CHAPTER(Hash chapter);
```

## Parameters
* **chapter**:

## Research
```json
{
 "rva": "0x044CAED0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Writes the session object DAT_149e24d98 +0x1c8 when it changes (notifying first); scripts pass joaat chapter3/chapter5 behind a tunable bool, next to 0xF307 which sets +0x1c0 of the same object"
}
```
