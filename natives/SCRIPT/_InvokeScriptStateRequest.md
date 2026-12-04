---
ns: SCRIPT
aliases: ["_INVALIDATE_SCRIPT_STATE_HASH", "_INVALIDATE_AMBIENT_SPAWN_GROUP_FOR_SCRIPT"]
confidence: rage.tools estimate low
---
## _INVOKE_SCRIPT_STATE_REQUEST

```c
// 0x72B00F2F7F2ACB0B
void _INVOKE_SCRIPT_STATE_REQUEST(Hash scriptHash);
```

## Parameters
* **scriptHash**:

## Research
```json
{
 "rva": "0x04BCF260",
 "calls": 103,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: body is hold-table adder 141dc53d0(0x14a9ec928, category 0, hash); no spawn group. Twin of category-1 adder 0x0B8F and of remover 0xB715 _REVOKE_SCRIPT_STATE_REQUEST. Sorts after _INVOKE_SCRIPT_INTERRUPT_REQUEST, before IS_AI_DECISION_FLAG_SET."
}
```
