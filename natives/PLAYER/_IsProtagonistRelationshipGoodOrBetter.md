---
ns: PLAYER
aliases: ["_IS_PROTAGONIST_MODE_ELEVATED"]
confidence: rage.tools iter2-medium
---
## _IS_PROTAGONIST_RELATIONSHIP_GOOD_OR_BETTER

```c
// 0x40077D8A2516D4DC
BOOL _IS_PROTAGONIST_RELATIONSHIP_GOOD_OR_BETTER();
```

## Return value

## Research
```json
{
 "rva": "0x04503610",
 "calls": 33,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Player manager 0x14a94b7a8 level +0x194 > 1 (levels 0..3), complement of sibling _IS_PROTAGONIST_RELATIONSHIP_BELOW_GOOD (<2); scripts set dialogue var to High when true. Same test as 0x618C; sits between _BELOW_GOOD and _HIGH"
}
```
