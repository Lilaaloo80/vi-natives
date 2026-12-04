---
ns: SCRIPT
confidence: rage.tools exe-ghidra-medium
---
## _TAG_RESET_SCOPE_PED_STATES

```c
// 0xB20705DDFA4B039A
void _TAG_RESET_SCOPE_PED_STATES(int scope);
```

## Parameters
* **scope**:

## Research
```json
{
 "rva": "0x044683D0",
 "calls": 63,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(scope): walks the scope entry (142a1dcb0, shared with _TAG_RESET_SCOPE_PED_STATES_WITH_EXCEPTIONS) and resets ped/perschar items' states and decorators; called in mission cleanup with the scope."
}
```
