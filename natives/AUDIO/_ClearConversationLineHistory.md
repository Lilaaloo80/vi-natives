---
ns: AUDIO
aliases: ["_CLEAR_CONVERSATION_HISTORY_FOR_SCRIPTED_CONVERSATION"]
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_CONVERSATION_LINE_HISTORY

```c
// 0xCADBD4B810AEDBD1
void _CLEAR_CONVERSATION_LINE_HISTORY(int conversation);
```

## Parameters
* **conversation**:

## Research
```json
{
 "rva": "0x04BF2940",
 "calls": 738,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Removes every history entry matching the id from the dialogue manager's list (+0xA00..+0xA20) and invalidates them; scripts call it on a conversation handle before IS_SCRIPTED_CONVERSATION_PLAYING; modpapi suggests ..._FOR_SCRIPTED_CONVERSATION, which breaks the order. [RDR2 same native: _CLEAR_CONVERSATION_HISTORY_FOR"
}
```
