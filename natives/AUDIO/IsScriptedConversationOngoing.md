---
ns: AUDIO
aliases: ["_IS_SCRIPTED_CONVERSION_ONGOING"]
confidence: rage.tools exe-ghidra-medium-official
---
## IS_SCRIPTED_CONVERSATION_ONGOING

```c
// 0xF5F5E1980FE3A8F1
BOOL IS_SCRIPTED_CONVERSATION_ONGOING(int conversation);
```

## Parameters
* **conversation**:

## Return value

## Research
```json
{
 "rva": "0x04BF6970",
 "calls": 1318,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "144c06360: conversation lookup, flag +0x218 bit 4 and state +0x19c == 7; sole official name in the window LOADED<x<PLAYING; 1318 script calls gating restart/pause of conversations (GTA V version takes no arg) [RDR2 same native: _IS_SCRIPTED_CONVERSION_ONGOING] [RDR2 same native: _IS_SCRIPTED_CONVERSION_ONGOING] [RDR2 s"
}
```
