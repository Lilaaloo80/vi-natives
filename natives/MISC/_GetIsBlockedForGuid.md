---
ns: MISC
aliases: ["_GET_IS_ANY_ITEM_WITH_GUID"]
confidence: rage.tools estimate low
---
## _GET_IS_BLOCKED_FOR_GUID

```c
// 0xE309996C4B25D9CB
BOOL _GET_IS_BLOCKED_FOR_GUID(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A837E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: true when the guid key is in set 0x14a922ce8, which only 0xC5C9 fills or empties; vehicleracing saves it at start and restores it via 0xC5C9 at cleanup. Noun shared with the setter, guessed."
}
```
