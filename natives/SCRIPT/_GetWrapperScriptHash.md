---
ns: SCRIPT
aliases: ["_GET_WRAPPER_SCRIPT_ID"]
confidence: rage.tools estimate low
---
## _GET_WRAPPER_SCRIPT_HASH

```c
// 0xB26F723EC6E0F618
Hash _GET_WRAPPER_SCRIPT_HASH(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E88BD0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: resolves the thread to a related thread (resolver of HAS_ADDITIONAL_TEXT_LOADED), returns its +0x420, the int set by _SET_PROGRAM_GUID_FOR_THREAD, else hash(\"\"). Called with GET_ID_OF_THIS_THREAD. Window GET_WITNESS_INFO_FOR_PED..HAS_ADDITIONAL_TEXT."
}
```
