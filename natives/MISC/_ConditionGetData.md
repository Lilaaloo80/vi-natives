---
ns: MISC
aliases: ["CONFIG_GET_VALUE"]
confidence: rage.tools iter2-medium
---
## _CONDITION_GET_DATA

```c
// 0xCF7B019CE3A92DC9
BOOL _CONDITION_GET_DATA(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CCF760",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Binary-searches sorted table 149df7a18 that _CONDITION_ACTIVATE registers into, writes {hash, 8-byte data (default record if absent)} to out; always returns 1. native.cs wrappers read f_4/f_8 of the result."
}
```
