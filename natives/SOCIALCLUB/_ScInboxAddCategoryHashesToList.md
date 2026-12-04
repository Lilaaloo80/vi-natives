---
ns: SOCIALCLUB
confidence: rage.tools exe-ghidra-medium
---
## _SC_INBOX_ADD_CATEGORY_HASHES_TO_LIST

```c
// 0x3A790A69AA5B1055
void _SC_INBOX_ADD_CATEGORY_HASHES_TO_LIST(Hash feed, Any* hashes);
```

## Parameters
* **feed**:
* **hashes**:

## Research
```json
{
 "rva": "0x04C16500",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Appends fixed category hashes to a script HashString[] per feed: 0x88DA788A -> {0xef518408, 0x393c17f4, 0x52fd4b76, 0x6b6ba9bc, 0xddb61dde}, 0xF10E895C -> {0x69e0b8df, ...}; script passes 0xF10E895C and an empty array."
}
```
