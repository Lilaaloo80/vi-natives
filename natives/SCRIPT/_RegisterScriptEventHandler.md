---
ns: SCRIPT
aliases: ["_SET_WATCHED_SCRIPT_ITEMS_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _REGISTER_SCRIPT_EVENT_HANDLER

```c
// 0x50F5DDF10038C824
void _REGISTER_SCRIPT_EVENT_HANDLER(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x029CC570",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "stores a System.Delegate in current thread +0x4b8+0xb0; shared.cs registers a method that walks event groups with _GET_EVENT_COUNT/0x5C58, then NETWORK_SET_SCRIPT_READY_FOR_EVENTS(true); between _POST_SCRIPT_SIGNAL and _START_WATCHING"
}
```
