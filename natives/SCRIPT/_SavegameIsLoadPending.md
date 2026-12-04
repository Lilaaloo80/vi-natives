---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _SAVEGAME_IS_LOAD_PENDING

```c
// 0x91C7DC428878E14F
BOOL _SAVEGAME_IS_LOAD_PENDING();
```

## Return value

## Research
```json
{
 "rva": "0x04461D70",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0/1 leaf returning byte 149df77c0, the flag that makes _REQUEST_SAVE refuse; set by a load state machine. bankheistfinale returns early and shared skips 0x32F9 while true. Sorts _SAVEGAME_IS_IN_PROGRESS < x < _SAVEGAME_IS_PERSCHAR_DATA_VALID."
}
```
