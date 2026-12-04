---
ns: DATABINDING
aliases: ["_DATABINDING_READ_DATA_BOOL"]
confidence: rage.tools iter1-high
---
## _READ_DATA_BOOL

```c
// 0x92832914A11042B4
BOOL _READ_DATA_BOOL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044CCDD0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "145808ee0/145808f10 reads 1-byte bool from databinding manager 0x149e24970 via 145808f90 (shared with official DATABINDING_READ_INT at 0x044CCE30). Matches RDR3 _DATABINDING_READ_DATA_BOOL; unprefixed C++ ReadDataBool fits EVENTS_UI_POP..UILOG_SET. [RDR2 same native: _DATABINDING_READ_DATA_BOOL] [RDR2 same native: _DAT"
}
```
