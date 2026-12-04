---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_KEY_COUNT

```c
// 0x5A8ADE4B0F7A70F5
void _SET_PLAYER_ACTION_PROMPT_KEY_COUNT(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507640",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: requests input mode 0xFECD3795 and queues command 0x146625c30 {int} (family of 0xD5BE/0x8858); moneykidnap passes 16 or 28. Must sort ItemPrice<X<PromptLabelText, so the KEY_ family is kept; meaning guessed"
}
```
