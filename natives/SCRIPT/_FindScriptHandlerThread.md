---
ns: SCRIPT
confidence: rage.tools exe-ghidra-medium
---
## _FIND_SCRIPT_HANDLER_THREAD

```c
// 0x8EF2A9CC2B86553B
int _FIND_SCRIPT_HANDLER_THREAD(int handlerId);
```

## Parameters
* **handlerId**:

## Return value

## Research
```json
{
 "rva": "0x044FEA80",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "FUN_145505ae0 scans table DAT_147bc4e38 (count DAT_147bc4e34, stride 0x18) for key == id and returns its thread id (+0xC), pruning dead entries; shared.cs feeds result to IS_THREAD_ACTIVE; shares helper with _FIND_SCRIPT_HANDLER"
}
```
