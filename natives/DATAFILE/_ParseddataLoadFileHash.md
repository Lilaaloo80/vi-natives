---
ns: DATAFILE
confidence: rage.tools iter1-high
---
## _PARSEDDATA_LOAD_FILE_HASH

```c
// 0xA0EA9D0D2682726F
int _PARSEDDATA_LOAD_FILE_HASH(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD4FB0",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Exact RDR2 match DATAFILE::_PARSEDDATA_LOAD_FILE_HASH (1/1). 0x03CD4FB0->0x143ce0e20 calls vfunc +0x18 on parseddata manager 0x14aad45a0, returning handle +0x10 or -1; called after _PARSEDDATA_DOES_FILE_EXIST; fits PARSEDDATA_IS_FILE_LOADED..PAUSE_CLOCK."
}
```
