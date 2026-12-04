---
ns: BUILTIN
confidence: rage.tools iter2-medium
---
## _SET_THIS_SCRIPT_STATE_CALLBACK

```c
// 0xE45695FB6E92CCDA
void _SET_THIS_SCRIPT_STATE_CALLBACK(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03DDF210",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(delegate|0): drops the thread's old subscription (+0x2b4) and registers the delegate in a callback pool; scriptbase passes a handler that reads _GET_PAUSE_STATE_FLAGS, later 0 to clear. Sits before SET_THIS_THREAD_PRIORITY; noun inferred"
}
```
