---
ns: HUD
aliases: ["_CLEAR_DISPLAYED_MESSAGES_OF_TYPE", "_STOP_ACTIVE_MESSAGES_OF_TYPE"]
confidence: rage.tools estimate low
---
## _STOP_ALL_HUD_MESSAGES_OF_TYPE

```c
// 0xD462AAF772414BFB
void _STOP_ALL_HUD_MESSAGES_OF_TYPE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD000",
 "calls": 41,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: queues command {3, type} on UI message manager queue +0x1418 (same queue as _PLAY_HUD_MESSAGE_*); bankheistfinale passes type 4 after clearing the cached objective. 'Stop' inferred from the command id."
}
```
