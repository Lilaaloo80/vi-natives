---
ns: MISC
aliases: ["_GET_HASH_OF_GUID"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_GUID_HASH

```c
// 0xC5DCDCD7FA57F0DE
unsigned int _GET_GUID_HASH(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E859B0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "2-cell System.Guid: 14011bcf0/144fcb220 format the GUID into a 256-byte string, 144fc21d0 (GET_HASH_KEY's hasher) hashes it; scripts cast Cells2 guid fields and use the uint. Sorts before GET_HASH_KEY so not GET_HASH_OF_GUID."
}
```
