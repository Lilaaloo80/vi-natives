---
ns: SCRIPT
aliases: ["_SYNC_GET_COMPONENT_OF_TYPE", "_TAG_GET_DATA_OF_TYPE"]
confidence: rage.tools estimate low
---
## _SYNC_GET_DATA_AS_OBJECT_OF_TYPE

```c
// 0xE39FA1BCB7FD8F66
BOOL _SYNC_GET_DATA_AS_OBJECT_OF_TYPE(int tag, Hash type, Any* out_data);
```

## Parameters
* **tag**:
* **type**:
* **out_data**:

## Return value

## Research
```json
{
 "rva": "0x044653D0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: resolves arg2 (BUILTIN._GET_TYPE_HANDLE) in a type map, walks id's member list (142b399c0/142b398f0) for the entry of that type, writes the managed object out. At 0x044653D0 SubmitScriptEvent < x < SyncGetDataAsPlacement; TAG block starts 0x04465B40."
}
```
