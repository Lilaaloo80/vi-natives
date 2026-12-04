---
ns: MISC
aliases: ["_GET_TABLE_ENTRY_LIST", "_GET_TEXT_THREAD_PARTICIPANTS"]
confidence: rage.tools iter2-medium
---
## _GET_TEXT_MESSAGE_THREAD_PARTICIPANTS

```c
// 0xE6730FDAA0BDEE03
Entity _GET_TEXT_MESSAGE_THREAD_PARTICIPANTS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD35A0",
 "calls": 20,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "Text-message system 0x1492dfb80 map +0x78/+0x80 (0x18-byte entries) -> span {ptr,count,stride 4} of hashes; key is f_8 of _GET_MESSAGE_THREAD_DATA's record; scripts compare items with raul/partner hash. Sorts after _GET_TEXT_MESSAGE_SLOT_COUNT."
}
```
