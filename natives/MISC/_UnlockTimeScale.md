---
ns: MISC
aliases: ["_UNBLOCK_SCRIPT_REQUEST"]
confidence: rage.tools estimate low
---
## _UNLOCK_TIME_SCALE

```c
// 0x5DE8427DFFAFF878
void _UNLOCK_TIME_SCALE();
```

## Research
```json
{
 "rva": "0x03E92F30",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: adds the current thread's hold to category 4 of hold table 0x14a9ec928 (adder 141dc53d0); _RESET_TIME_SCALE_EFFECTS removes category 4. One call: screen faded out, then SET_TIME_SCALE(5.0); later remover + SET_TIME_SCALE(1.0). Verb guessed."
}
```
