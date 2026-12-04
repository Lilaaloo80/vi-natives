---
ns: PERSCHAR
aliases: ["_PAUSE_PERSCHAR_SPAWNING"]
confidence: rage.tools r1-medium
---
## _PAUSE_PERSCHAR_STREAMING

```c
// 0x5B6ECB8753541626
void _PAUSE_PERSCHAR_STREAMING(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD2C30",
 "calls": 82,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Perschar by hash -> sets +0x1a2 over the node tree, the byte _ALLOW_PERSCHAR_STREAMING clears (+0x1a0 is _PAUSE_PERSCHAR_SPAWN 0x42C4). Old SPAWNING sorted before SPAWN (shorter prefix last) but sits after it; STREAMING fits 0x42C4<x<0x418F."
}
```
