---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _GET_RELATIONSHIP_VALUE

```c
// 0x90E741FD01D39097
float _GET_RELATIONSHIP_VALUE();
```

## Return value

## Research
```json
{
 "rva": "0x045018B0",
 "calls": 7,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "returns float from relationship manager DAT_14a94b7a8 +0x17c; story000 compares it with _GET_RELATIONSHIP_STAT_INT thresholds and picks \"loss\" when it drops"
}
```
