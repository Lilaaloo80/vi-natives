---
ns: DATABINDING
aliases: ["_SET_THREAD_CALLBACK_SECONDARY", "_DATABINDING_SET_SCRIPT_POST_CALLBACK"]
confidence: rage.tools iter1-medium
---
## _REGISTER_SCRIPT_POST_CALLBACK

```c
// 0x81C0D8996594720F
void _REGISTER_SCRIPT_POST_CALLBACK(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CCFE0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "141501670 stores per-thread delegate in 0x1474f92b0/b8 slot 1 (+0x1c/+0x20), twin of 0xFC60 (slot 0); native.cs:33321 registers func_00865B dispatching type_2B891CB4BE6C73FD on databinding objects (shared.cs:1237018). Sorts Post < Pre."
}
```
