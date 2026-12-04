---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_SCALE

```c
// 0x9716FF6D86EA6F24
void _SET_PLAYER_ACTION_PROMPT_SCALE(int p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507A70",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: queues command 0x146625b70 {float} on the action, no input mode change; callers pass 1.0/1.5/10.0 or a table value right before 0x8858. Sorts RadialProgress<X<PromptStyle; role of the float guessed"
}
```
