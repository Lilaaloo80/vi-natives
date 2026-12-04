---
ns: ITEMSETS
confidence: corroborated
---
## CREATE_ITEMSET

```c
// 0xCCDFF9A55E50E9F7
ScrHandle CREATE_ITEMSET(BOOL p0);
```

Creates a new, empty itemset registered with the calling game script thread and returns its handle; the handle is then passed to the other ITEMSETS natives and released with DESTROY_ITEMSET.

### Context requirement
The handler builds the itemset object, then asks the manager stored at offset 0x378 of the current game script thread to register it. When no game script thread is current (a console command or a plain vi-scripting script), that manager pointer is null and the handler dereferences it: calling `CreateItemset(true)` from the console raised an access violation (0xC0000005, read of 0x0) at game+0xd3b915, which the runtime caught (the native lock was released and the game kept running). Treat the native as unusable from vi-scripting and never call it again after such a fault.

### Parameter
The boolean is not interpreted by the handler itself; it is stored as a single byte (offset 0x30) of the new itemset object. Scripts pass `true` in 481 of 500 sampled calls and `false` in 19, both for itemsets that are filled, read and destroyed within a few lines (`_GET_ENTITIES_NEAR_POINT`, `GET_ITEMSET_SIZE`, `GET_INDEXED_ITEM_IN_ITEMSET`) and for itemsets kept in a script variable and reused with `_CLEAR_ITEMSET`. What the flag changes is not shown by the code read here and remains unknown.

### Typical use in scripts
`local itemset = CreateItemset(true)`, fill it with a native that takes an itemset (for example the `_GET_ENTITIES_NEAR_POINT` family), loop over `GetItemsetSize` / `GetIndexedItemInItemset`, then `DestroyItemset(itemset)`. Some callers test the result with `IsItemsetValid` or compare it to 0 before use; the code read here does not show when the handle would be 0.

## Parameters
* **p0**: Boolean stored in the new itemset object; scripts almost always pass true. Its exact effect is unknown.

## Return value
Handle of the new itemset, to pass to the other ITEMSETS natives.

## Research
```json
{
 "rva": "0x03E83890",
 "calls": 866,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xA1AF16083320065A (CREATE_ITEMSET)"
}
```
