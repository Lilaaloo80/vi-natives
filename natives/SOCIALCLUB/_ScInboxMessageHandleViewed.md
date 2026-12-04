---
ns: SOCIALCLUB
aliases: ["_RESET_GUID_ENTITY_TIMER", "_SC_INBOX_MESSAGE_MARK_FOR_DURATION"]
confidence: rage.tools estimate low
---
## _SC_INBOX_MESSAGE_HANDLE_VIEWED

```c
// 0x48F4E68CB83A49BF
void _SC_INBOX_MESSAGE_HANDLE_VIEWED(Entity p0, BOOL p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04C16890",
 "calls": 12,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: per-message form of _SC_INBOX_MARK_MESSAGES (14323eae0 -> 14323e980(msg,1,bool,ms)); gamemodes passes (guid,0,5000) over listed items, (guid,1,10000) after handling one. Window GiveReward<x<HasReward forbids MESSAGE_MARK."
}
```
