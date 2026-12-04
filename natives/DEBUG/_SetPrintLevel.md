---
ns: DEBUG
aliases: ["_0x93ABE68735F453C8"]
confidence: rage.tools estimate low
---
## _SET_PRINT_LEVEL

```c
// 0x93ABE68735F453C8
void _SET_PRINT_LEVEL(int level);
```

## Parameters
* **level**:

## Research
```json
{
 "rva": "0x03CCFE30",
 "calls": 0,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: (int) 143ce98f0 stores it at 0x147450d48 (+0x28 of the debug print stream 0x147450d20 the PRINT* natives write); reader of the field not traced; follows _PRINTSTRING, subblock boundary."
}
```
