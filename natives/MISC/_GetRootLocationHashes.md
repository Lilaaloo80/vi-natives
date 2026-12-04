---
ns: MISC
aliases: ["GET_SAVE_SLOT_INDEX", "_GET_SAVED_TAG_HASHES"]
confidence: rage.tools estimate low
---
## _GET_ROOT_LOCATION_HASHES

```c
// 0x5EC56300AD7D1084
Any _GET_ROOT_LOCATION_HASHES();
```

## Return value

## Research
```json
{
 "rva": "0x03E87750",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: walks the active location set list (1498f80b8 +0x14/+0x18), skips entries flagged 0x10/8, group members (as _GET_GROUP_MEMBER_HASHES) and set members, returns a hash array; shared.cs then calls _TRY_GET_LOCATION_TYPE_DATA on each."
}
```
