---
ns: SCRIPT
aliases: ["_REVOKE_SCRIPT_PED_REQUEST"]
confidence: rage.tools estimate low
---
## _REVOKE_SCRIPT_STATE_REQUEST

```c
// 0xB715BE854CEFEE53
void _REVOKE_SCRIPT_STATE_REQUEST(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD57A0",
 "calls": 199,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: removes the caller's (hash) hold from category 0 of hold table 0x14a9ec928 (141dc5300); the category-0 adder is 0x72B00F2F7F2ACB0B. 199 calls with the script's own hash behind a flag bit; sorts after the category-1 remover. Effect unknown."
}
```
