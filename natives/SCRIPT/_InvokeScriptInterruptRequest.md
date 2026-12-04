---
ns: SCRIPT
aliases: ["_INTERRUPT_SYSTEM_FOR_SCRIPT"]
confidence: rage.tools estimate low
---
## _INVOKE_SCRIPT_INTERRUPT_REQUEST

```c
// 0x0B8F0D65765931F0
void _INVOKE_SCRIPT_INTERRUPT_REQUEST(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BCF210",
 "calls": 28,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: adds (thread, hash) to category 1 of hold table 0x14a9ec928 (141dc53d0); paired with the category-0 adder 0x72B0 and SET_PLAYER_CONTROL off; remover _REVOKE_SCRIPT_INTERRUPT_REQUEST. Category effect not traced; INVOKE pairs REVOKE."
}
```
