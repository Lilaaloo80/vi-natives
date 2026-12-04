---
ns: DATABINDING
aliases: ["DATABINDING_REMOVE_DATA_ENTRY", "_DATABINDING_REMOVE_DATA_ENTRY"]
confidence: rage.tools iter1-high
---
## _REMOVE_DATA_ENTRY

```c
// 0xFABE0D25F5166C72
void _REMOVE_DATA_ENTRY(Hash entryId);
```

## Parameters
* **entryId**:

## Research
```json
{
 "rva": "0x044CD300",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "1444d0e50 checks container 0x149e24980, resolves root on 0x149e24970 (14230d1f0, shared with DATABINDING_READ_INT) and removes entryId (14230ca90); native.cs:13133, shared.cs:94047. Matches RDR3 _DATABINDING_REMOVE_DATA_ENTRY; C++ RemoveDataEntry fits window. [RDR2 same native: _DATABINDING_REMOVE_DATA_ENTRY] [RDR2 sam"
}
```
