---
ns: DATABINDING
aliases: ["_SET_THREAD_CALLBACK_PRIMARY", "_DATABINDING_SET_SCRIPT_PRE_CALLBACK"]
confidence: rage.tools iter1-medium
---
## _REGISTER_SCRIPT_PRE_CALLBACK

```c
// 0xFC60D4FAC8B8742B
void _REGISTER_SCRIPT_PRE_CALLBACK(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD030",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "141867cc0 stores per-thread delegate in 0x1474f92b0/b8 slot 0 (+0x14/+0x18), twin of 0x81C0 (slot 1); native.cs:33320 registers func_00863A dispatching interface type_1EA1E558E62FAD91 right before 0x81C0. Unprefixed C++ RegisterScriptPreCallback fits window."
}
```
