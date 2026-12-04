---
ns: MISC
aliases: ["_HAS_DEEPLINK_RESPONSE", "_HAS_PENDING_DEEPLINK_RESPONSE"]
confidence: rage.tools estimate low
---
## _HAS_QUEUED_DEEPLINK

```c
// 0x4772AFEDF55520CC
BOOL _HAS_QUEUED_DEEPLINK();
```

## Return value

## Research
```json
{
 "rva": "0x03CD38A0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0/1: returns singleton(14154c9a0)+8 != 0, the second record that _RELEASE_DEEPLINK promotes to pending after freeing the current one. Site then reads _GET_DEEPLINK_CONTEXT. GTA V analogue HAS_PENDING_SCRIPT_ROUTER_LINK (same 0/1 shape)."
}
```
