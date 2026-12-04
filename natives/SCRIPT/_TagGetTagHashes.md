---
ns: SCRIPT
confidence: rage.tools exe-ghidra-medium
---
## _TAG_GET_TAG_HASHES

```c
// 0x30C707A4C482EF90
Any _TAG_GET_TAG_HASHES(int tag, int scope);
```

## Parameters
* **tag**:
* **scope**:

## Return value

## Research
```json
{
 "rva": "0x044679F0",
 "calls": 34,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "(tag,scope) -> span {ptr,count} from 141817e90 (shared with _TAG_GET_TAG_HASHES_OF_ENTITY, _TAG_IS_IN_LABEL); scripts iterate the label hashes and pass it as a filter. Prefix of the neighbour, sorts after it."
}
```
