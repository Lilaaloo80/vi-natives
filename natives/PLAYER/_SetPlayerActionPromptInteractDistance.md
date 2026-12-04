---
ns: PLAYER
aliases: ["_SET_PLAYER_ACTION_PROMPT_ITEM_PRICE"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_INTERACT_DISTANCE

```c
// 0xFFF1E79D2F051FFC
void _SET_PLAYER_ACTION_PROMPT_INTERACT_DISTANCE(int p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045075F0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: queues command 0x146625ba0 {float}; storyhubs passes virtual Method_20/21 = 0.25/0.1 (siblings return offsets (0,-0.25,0)), never a cost (cost goes into LABEL_TEXT). Was ITEM_PRICE; window INPUT_WINDOW..KEY_COUNT."
}
```
