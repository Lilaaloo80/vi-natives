---
ns: SCRIPT
aliases: ["_SET_TRANSITION_BUSY_STATE"]
confidence: rage.tools iter2-stub
---
## _SET_GAME_MODE_UI_STATE

```c
// 0xA8A34E5AC8A36D95
void _SET_GAME_MODE_UI_STATE(Any p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C17AD0",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Stub: handler only takes and releases the script lock, both args unused. gamemodes calls (0,0)/(1,0) on a transition path next to UI field-changed events; name is a placeholder from context."
}
```
