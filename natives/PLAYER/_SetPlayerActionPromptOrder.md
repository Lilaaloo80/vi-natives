---
ns: PLAYER
aliases: ["_SET_INTERACTION_PRIORITY", "_SET_PLAYER_ACTION_PROMPT_PRIORITY"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_ORDER

```c
// 0xD4F9C2B334B25C21
void _SET_PLAYER_ACTION_PROMPT_ORDER(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045078C0",
 "calls": 104,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: queues command 0x146625c60 {int} on the class-0xD5CBB7E8 action; scripts pass 1, 10 or i+5 across sibling options of one group: a display order. PRIORITY dropped (hash priority is _REQUEST_INTERACTION_PRIORITY). PromptLabel<X<ProcessHash"
}
```
