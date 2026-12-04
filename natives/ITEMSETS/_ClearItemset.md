---
ns: ITEMSETS
confidence: rage.tools listing-guess
---
## _CLEAR_ITEMSET

```c
// 0xF6411EB9DF5B40F1
void _CLEAR_ITEMSET(ItemSet itemset);
```

Empties an itemset: every item it holds is released and its size becomes 0, while the handle stays valid for refilling or for DESTROY_ITEMSET.

### What the handler does
The handle is looked up in a handle pool (index in the upper bits, a generation check in the low bits); 0 and -1 are rejected without touching anything, and a stale or unknown handle gives no object. When the object found has the expected class (type id 0x129A1749 in the check), the handler walks its entry array from the last to the first, releases each non-empty entry under a lock, then sets the entry count (offset 0x2C) to 0. A handle that does not resolve is silently ignored, so unlike the create and destroy natives this one does not need a current game script thread to avoid a fault.

### Usage in scripts
- Reuse: a script keeps one itemset in a variable and calls `_CLEAR_ITEMSET` before each refill (`0x0206057F.cs:383`, `airportheistcateringtruck.cs:4480`, which clears right after reading `GET_ITEMSET_SIZE`).
- Cleanup: called right before `DESTROY_ITEMSET`.
- Early out: `airportheistbondbeach.cs:710` clears the set when the search returned no result.

No run was possible: an itemset handle can only be created from a game script thread (CREATE_ITEMSET faulted from the console), so the effect on a live set was not observed, and the pool the handle belongs to was read from code only. The example below was not run.

## Parameters
* **itemset**: Handle of the itemset to empty, as returned by CREATE_ITEMSET.

## Examples
Empty an itemset before refilling it

```lua
ClearItemset(itemset)
local size = GetItemsetSize(itemset)
print(size)
```

## Research
```json
{
 "rva": "0x03E83020",
 "calls": 65,
 "arg_cells": 1,
 "return_cells": 0
}
```
