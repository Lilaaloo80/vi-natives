---
ns: PLAYER
confidence: rage.tools estimate low
---
## _GET_PROMPT_TARGET_ENTITY

```c
// 0x23E1FA79050558B9
Entity _GET_PROMPT_TARGET_ENTITY();
```

## Return value

## Research
```json
{
 "rva": "0x04BCE380",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 2,
 "evidence": "LOW: no args; local player comp +0x1080, if +0xb4 bit 1 set returns entity handle +0xf8 as a script ref (0 otherwise); story000 checks its model against a list. Shares source with 0x181F. Noun guessed."
}
```
