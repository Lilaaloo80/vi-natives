---
ns: SCRIPT
aliases: ["_SCRIPT_STOP_INTERRUPTING_SYSTEM"]
confidence: rage.tools estimate low
---
## _REVOKE_SCRIPT_INTERRUPT_REQUEST

```c
// 0x0A7E1E76CA3769B7
void _REVOKE_SCRIPT_INTERRUPT_REQUEST(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD5750",
 "calls": 54,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: removes the caller's (hash) hold from category 1 of hold table 0x14a9ec928 (141dc5300); adder is 0x0B8F. Always called with the category-0 remover. Sorts _REVIVE_PERSCHAR < x < category-0 twin; category effect unknown."
}
```
