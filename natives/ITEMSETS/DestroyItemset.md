---
ns: ITEMSETS
confidence: corroborated
---
## DESTROY_ITEMSET

```c
// 0xEFAB646D8ED43960
void DESTROY_ITEMSET(ScrHandle itemset);
```

Releases an itemset created with CREATE_ITEMSET, asking the current game script thread's itemset manager to free it; scripts call it once they are done with the set, usually right after _CLEAR_ITEMSET.

### Context requirement
The handler passes the handle to a helper that fetches the itemset manager from the current game script thread (offset 0x378 of the thread object) and immediately calls a virtual method of that manager (slot +0xA8, with type 0x19, the handle and a final flag set to 1). The helper returns 0 when no game script thread is current and the call then reads the vtable of a null pointer. CREATE_ITEMSET already faulted on the same missing manager from the console, and no itemset handle can be obtained without it, so this native was not run: it is documented from the code and the scripts only.

### Usage in scripts
The handle is never used again after the call; scripts zero the variable that held it (`p0.f_28 = 0`). The common release sequence is `_CLEAR_ITEMSET(itemset)` followed by `DESTROY_ITEMSET(itemset)`, but many scripts call DESTROY_ITEMSET alone on a set they just filled and read. Scripts also destroy an itemset on the path where the filling native found nothing (count <= 0).

The code read does not show what happens when the handle is 0 or already destroyed.

## Parameters
* **itemset**: Handle returned by CREATE_ITEMSET.

## Research
```json
{
 "rva": "0x03E83B00",
 "calls": 1448,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x712BC69F10549B92 (DESTROY_ITEMSET)"
}
```
