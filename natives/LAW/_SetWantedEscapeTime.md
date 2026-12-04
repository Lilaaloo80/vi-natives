---
ns: LAW
confidence: rage.tools exe-ghidra-medium
---
## _SET_WANTED_ESCAPE_TIME

```c
// 0xF1DA91BC5BD3E664
void _SET_WANTED_ESCAPE_TIME(int incident, int timeMs, BOOL force);
```

## Parameters
* **incident**:
* **timeMs**:
* **force**:

## Research
```json
{
 "rva": "0x03E91C70",
 "calls": 22,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Stores the time at +0xb1c4 and, while the incident timer runs, at +0xb1c0 (-2 = computed default from escape data *1000); shares helpers with _RESET_WANTED_ESCAPE_TIME; scripts pass 50000/80000, -1, 1."
}
```
