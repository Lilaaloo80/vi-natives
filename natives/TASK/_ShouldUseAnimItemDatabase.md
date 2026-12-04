---
ns: TASK
aliases: ["_ARE_ANIM_ITEM_ASSETS_STREAMED"]
confidence: rage.tools iter2-stub
---
## _SHOULD_USE_ANIM_ITEM_DATABASE

```c
// 0x883D8E185F579543
BOOL _SHOULD_USE_ANIM_ITEM_DATABASE();
```

## Return value

## Research
```json
{
 "rva": "0x04953210",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Stub: writes constant 1 to the return; scripts skip _CREATE_ANIM_NODE_FROM_DICTIONARY's lookup unless it is 0. Sibling of 0x883D8E16 (constant 0); name a guess."
}
```
