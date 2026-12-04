---
ns: MISC
confidence: rage.tools iter2-medium
---
## _IS_ENTITY_ENTERING_OR_EXITING_ELEVATOR

```c
// 0xCFC87BA6400A3F2D
BOOL _IS_ENTITY_ENTERING_OR_EXITING_ELEVATOR(int p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C19E20",
 "calls": 77,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Elevator car (+0x90) record: tests the entity handle against its two transit lists +0x2c/+0x30 and +0x3c/+0x40; _IS_ENTITY_IN_ELEVATOR tests list +0x1c/+0x20. Scripts test both together. Sorts _INSTRUCT_ELEVATOR_TO_OPEN_DOORS < x < _IS_ENTITY_IN_ELEVATOR."
}
```
