---
ns: MISC
aliases: ["_CONNECT_ID_PAIR"]
confidence: rage.tools iter2-medium
---
## _CONFIGURE_COOLDOWN_CONDITION_MULTIPLIER

```c
// 0x18F2B7D8F3B285A6
void _CONFIGURE_COOLDOWN_CONDITION_MULTIPLIER(Hash p0, Hash p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A7FEF0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Appends (condition, float) to the cooldown's list in table 0x14a922f08; 142b26940 multiplies the duration by each entry whose hash passes _CONDITION_IS_ACTIVE's test before starting the cooldown. Sorts Conceal..Control."
}
```
