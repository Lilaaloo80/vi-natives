---
ns: HUD
aliases: ["_SHOW_WARNING_MESSAGE_WITH_OPTIONS"]
confidence: rage.tools iter2-medium
---
## _SHOW_DIALOG_WITH_OPTIONS

```c
// 0x8D57FCA15522B1C4
Any _SHOW_DIALOG_WITH_OPTIONS(Hash p0, Hash p1, Any* p2, Hash p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x044CE2F0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Packs up to 5 (label,bool) options with a mask, clamps style to 6 hashes (default 0x9E2894F1), queues on dialog manager 149e24df8 (as _REGISTER_DIALOG_CALLBACK), returns key (title,msg); native.cs stores the delegate under it."
}
```
