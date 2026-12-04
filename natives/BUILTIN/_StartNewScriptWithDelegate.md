---
ns: BUILTIN
aliases: ["START_NEW_SCRIPT_WITH_ARGS", "_START_NEW_SCRIPT_WITH_ARGS"]
confidence: rage.tools iter1-high
---
## _START_NEW_SCRIPT_WITH_DELEGATE

```c
// 0x5B66B36A0DF963D0
Hash _START_NEW_SCRIPT_WITH_DELEGATE(Any script, Any args);
```

## Parameters
* **script**:
* **args**:

## Return value

## Research
```json
{
 "rva": "0x03DDF3C0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03DDF3C0->0x142098c60 extracts managed delegate method/target (+8->+0x28,+0x20), packs {target,args}, launches thread returning id; 2/1 cells (not GTA5 4-arg const char* START_NEW_SCRIPT_WITH_ARGS); shared.cs:219366/1438429 beside START_NEW_SCRIPT_WITH_NAME_HASH"
}
```
