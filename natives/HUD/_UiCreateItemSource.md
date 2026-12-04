---
ns: HUD
aliases: ["_GET_ITEM_SELECTOR_SINGLETON", "_NEW_SCRIPT_OBJECT"]
confidence: rage.tools iter1-high
---
## _UI_CREATE_ITEM_SOURCE

```c
// 0xB89BC0616F45DACC
Any _UI_CREATE_ITEM_SOURCE();
```

## Return value

## Research
```json
{
 "rva": "0x044CC260",
 "calls": 11,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x044CC260->FUN_145bdcbc0 registers script class 0xDA7C2A51027CAE27 (0x149e24bf0) and returns refcounted instance; scriptbase.cs and shared.cs call .Initialize() then IUiItemSourceNative.Method_3(); starts the UI_* block (0x044CC260..0x044CE6A0) cleanly inside LIS window."
}
```
