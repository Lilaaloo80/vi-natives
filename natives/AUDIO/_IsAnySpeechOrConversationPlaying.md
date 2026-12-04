---
ns: AUDIO
aliases: ["_IS_ANY_CONVERSATION_PLAYING"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_ANY_SPEECH_OR_CONVERSATION_PLAYING

```c
// 0x0FE6A1905D353621
BOOL _IS_ANY_SPEECH_OR_CONVERSATION_PLAYING(BOOL thisScriptOnly);
```

## Parameters
* **thisScriptOnly**:

## Return value

## Research
```json
{
 "rva": "0x04BF5520",
 "calls": 2574,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Any conversation in the list whose state/flags pass the _IS_PED_IN_ANY_CONVERSATION test (state 6, or 7 with flag 0x8), optionally owned by the calling thread; 2574 call sites gate dialogue on it; must sort after 0x52E7, before IS_ANY_SPEECH_PLAYING [RDR2 same native: _IS_ANY_CONVERSATION_PLAYING] [RDR2 same native: _I"
}
```
