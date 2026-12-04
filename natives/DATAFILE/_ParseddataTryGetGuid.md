---
ns: DATAFILE
confidence: rage.tools exe-ghidra-medium
---
## _PARSEDDATA_TRY_GET_GUID

```c
// 0x8D855A807AA0B5BB
BOOL _PARSEDDATA_TRY_GET_GUID(int fileId, Hash key, Any* outGuid, int node);
```

## Parameters
* **fileId**:
* **key**:
* **outGuid**:
* **node**:

## Return value

## Research
```json
{
 "rva": "0x03CD51E0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Same lookup, then 141898b60 takes the entry's string and parses it into 16 bytes written to out[0..1]; shared.cs reads the out as a System.Guid"
}
```
