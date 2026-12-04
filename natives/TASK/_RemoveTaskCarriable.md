---
ns: TASK
confidence: rage.tools iter2-medium
---
## _REMOVE_TASK_CARRIABLE

```c
// 0x754907DB6142CB6A
void _REMOVE_TASK_CARRIABLE(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C21C0",
 "calls": 61,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Dynamic entity -> helper shared with DETACH_CARRIABLE_ENTITY/MAKE_OBJECT_NOT_CARRIABLE finds carriable task 0x15c (ped tree or object +0x70) and aborts it (140481d80, priority 1); scripts then clear carrying flags. Undoes TASK_CARRIABLE."
}
```
