---
ns: SCRIPT
aliases: ["_TAG_IS_IN_GROUP"]
confidence: rage.tools exe-ghidra-medium
---
## _TAG_IS_IN_LABEL_IN_SCOPE

```c
// 0xE5E82BF5CFC982B5
BOOL _TAG_IS_IN_LABEL_IN_SCOPE(int tag, int scope, Hash label);
```

## Parameters
* **tag**:
* **scope**:
* **label**:

## Return value

## Research
```json
{
 "rva": "0x04467DA0",
 "calls": 117,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(tag,scope,label): 142a1d660, the core shared with _TAG_IS_IN_LABEL, checks the tag entry in that scope for the label hash; scripts pass (tag, Hash(\"Chase\"), label). Sorts before _TAG_IS_IN_LABEL (prefix)."
}
```
