---
ns: SCRIPT
aliases: ["_DOES_SCRIPT_HANDLER_EXIST"]
confidence: rage.tools iter2-medium
---
## _DOES_TRACKED_CALLBACK_HAVE_REFS

```c
// 0x9552894B7CC68A7F
BOOL _DOES_TRACKED_CALLBACK_HAVE_REFS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FE5C0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "same table 147bc4e38: true when the entry with this id has count +8 > 0; shared.cs tests it after the 0x43DE release and only then drops/unregisters (0x3DF5) the entry; noun shared with 0x1B4F/0x93E7"
}
```
