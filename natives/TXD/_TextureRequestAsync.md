---
ns: TXD
aliases: ["_START_TEXTURE_REQUEST_ASYNC"]
confidence: rage.tools estimate low
---
## _TEXTURE_REQUEST_ASYNC

```c
// 0x6321D48241F15CF0
Any _TEXTURE_REQUEST_ASYNC(int p0, int p1, Any* p2, int p3);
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
 "rva": "0x04C17B10",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: allocates a 0x160-byte async request (vtable 1466fdf70), id +0x14c, type +0x154, start time; returns an awaitable Task<bool> that shared.cs awaits. Shares request helpers with _TEXTURE_REQUEST_HAS_LOADED; subblock boundary"
}
```
