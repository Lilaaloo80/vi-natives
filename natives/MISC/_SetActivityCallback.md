---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_ACTIVITY_CALLBACK

```c
// 0x266536A8D986F4B2
void _SET_ACTIVITY_CALLBACK(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8DC60",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: marks the script delegate and stores it in the callback slot 0x14a922db8 (0 clears); slot sits beside 0x14a922da8, the map _SET_ACTIVITY_TYPE_ENABLED (next handler) updates. gamemodes registers this.func_... and clears with 0."
}
```
