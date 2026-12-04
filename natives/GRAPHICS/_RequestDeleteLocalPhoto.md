---
ns: GRAPHICS
aliases: ["_REQUEST_ASSET_LOADED_CHECK", "_REQUEST_BOTH_PHOTO_VARIANTS"]
confidence: rage.tools iter2-medium
---
## _REQUEST_DELETE_LOCAL_PHOTO

```c
// 0x3F61A01D97F4E87F
BOOL _REQUEST_DELETE_LOCAL_PHOTO(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C11870",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Finds both list entries of the id in 0x1478cce70 (flag bit 8 clear/set), queues a type-9 command for each via 142895d80 and returns whether both queued; shared.cs then polls _STATUS_OF_DELETE_LOCAL_PHOTO(id), gamemodes evicts the oldest photo with it."
}
```
