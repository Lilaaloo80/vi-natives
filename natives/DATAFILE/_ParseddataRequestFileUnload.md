---
ns: DATAFILE
aliases: ["_PARSEDDATA_UNLOAD_FILE"]
confidence: rage.tools r1-medium
---
## _PARSEDDATA_REQUEST_FILE_UNLOAD

```c
// 0x3FA07E46ED6A980F
void _PARSEDDATA_REQUEST_FILE_UNLOAD(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD5070",
 "calls": 27,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Same native as RDR2 community _PARSEDDATA_UNLOAD_FILE: finds the parsed file by id and calls its release vfunc +0x20; scripts call it when done reading. Sits REQUEST_FILE_ASYNC<x<TRY_GET_ANY, so UNLOAD broke the 8-name run; meaning kept. [RDR2 same native: _PARSEDDATA_UNLOAD_FILE] [RDR2 same native: _PARSEDDATA_UNLOAD_"
}
```
