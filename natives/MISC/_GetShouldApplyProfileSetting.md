---
ns: MISC
aliases: ["_GET_SHOULD_WAIT_FOR_STREAMING"]
confidence: rage.tools iter1-medium
---
## _GET_SHOULD_APPLY_PROFILE_SETTING

```c
// 0x2AF962D0FF6A627F
BOOL _GET_SHOULD_APPLY_PROFILE_SETTING();
```

## Return value

## Research
```json
{
 "rva": "0x0445F400",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x0445F400->0x044830f0 checks profile settings mgr 0x14aad4500 (+0x20==1) key 0x457 (1111) > 0 via 0x140638570 (not float GET_USED_CREATOR_BUDGET). shared.cs:379651 ORs into UI/menu state override condition. Sorts in GET_SHAPE_TEST_RESULT..GET_SPAWN_COORDS."
}
```
