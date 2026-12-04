---
ns: LAW
confidence: rage.tools estimate low
---
## _UNREGISTER_LAW_RECORD_CALLBACK

```c
// 0xC97EB5637561E5B9
void _UNREGISTER_LAW_RECORD_CALLBACK(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C1B540",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: finds the delegate in list 0 of callback map 0x147bdbbb0 and removes it; shared.cs removes func_02B5A8, the delegate 0xCF65 registered. Twin of _REGISTER_LAW_RECORD_CALLBACK."
}
```
