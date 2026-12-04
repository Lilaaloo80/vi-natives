---
ns: OBJECT
aliases: ["RELEASE_ALL_COMMERCE_ITEM_IMAGES", "REMOVE_ALL_PORTABLE_PICKUPS"]
confidence: rage.tools iter1-medium
---
## _REMOVE_ALL_PORTABLE_PICKUPS

```c
// 0x5B9DDC114B38F026
void _REMOVE_ALL_PORTABLE_PICKUPS();
```

## Research
```json
{
 "rva": "0x04C16210",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04C16210->0x144c1cd10 walks object pool 0x14aad4560; for pickups (0x144f40610) matching local player ped 0x14ab56e38 and component +0x1f08 flags (0x143b16bb0), deletes via 0x1403c96c0; shared.cs:977945 & 1277727; 0/0 cells vs 1-arg REMOVE_ALL_PICKUPS_OF_TYPE."
}
```
