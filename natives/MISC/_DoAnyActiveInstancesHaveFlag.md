---
ns: MISC
aliases: ["_DO_ANY_INVENTORY_ITEMS_HAVE_FLAG", "_DO_ANY_FLAGGED_GUID_RECORDS_EXIST"]
confidence: rage.tools estimate low
---
## _DO_ANY_ACTIVE_INSTANCES_HAVE_FLAG

```c
// 0x9CF6E8769F46145F
BOOL _DO_ANY_ACTIVE_INSTANCES_HAVE_FLAG();
```

## Return value

## Research
```json
{
 "rva": "0x04A80BD0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: walks instance pool 0x14a922ec8 (record +0x50 == 1), keys each record guid (145258940) into content map 0x14a922c10, true if an entry has bit 0x40 of +0x5a; story000 shows a blocking help text when true. Pool noun per _SET_INSTANCE_*."
}
```
