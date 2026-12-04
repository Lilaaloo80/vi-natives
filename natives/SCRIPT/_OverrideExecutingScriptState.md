---
ns: SCRIPT
aliases: ["_SET_ACTIVE_SCRIPT_STATE", "_SET_EXECUTING_SCRIPT_STATE"]
confidence: rage.tools iter1-medium
---
## _OVERRIDE_EXECUTING_SCRIPT_STATE

```c
// 0x6DE2136BE44ECB8C
void _OVERRIDE_EXECUTING_SCRIPT_STATE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8C1F0",
 "calls": 18,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04A8C1F0(impl 0x4aa5c70) looks up active thread (+0x344!=7,+0x398==1) 16B GUID (+0x410) in map 0x14a922d10 (shared w/ _SET_DONT_INTERRUPT_THIS_SCRIPT) and writes record+0x44=state (0/3/7 in intro scripts). True O..P band (MODIFY..RAISE); win anchors C++ bumps."
}
```
