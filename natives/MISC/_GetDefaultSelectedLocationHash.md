---
ns: MISC
aliases: ["GET_DEBUG_FLAG", "_GET_DESIGNATED_ENTRY_ID"]
confidence: rage.tools estimate low
---
## _GET_DEFAULT_SELECTED_LOCATION_HASH

```c
// 0xD4FA814DA5711897
Hash _GET_DEFAULT_SELECTED_LOCATION_HASH();
```

## Return value

## Research
```json
{
 "rva": "0x03E851E0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: active location set 1498f80b8 (_TRY_SET_ACTIVE_LOCATION_SET): sub-record at +8 returns +0x20 else first of its list +0x18, else 0. story000 matches it against _GET_ROOT_LOCATION_HASHES list to pick the initial index."
}
```
