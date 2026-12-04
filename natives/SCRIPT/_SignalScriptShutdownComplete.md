---
ns: SCRIPT
aliases: ["_SKIP_STARTUP_WAIT", "_SHUTDOWN_PC_SCRIPTED_CONTROLS"]
confidence: rage.tools iter1-medium
---
## _SIGNAL_SCRIPT_SHUTDOWN_COMPLETE

```c
// 0xBD005E57FD17BD69
void _SIGNAL_SCRIPT_SHUTDOWN_COMPLETE();
```

## Research
```json
{
 "rva": "0x03E924C0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x03E924C0->0x03E95010 writes global byte 0x1498f78a0=1. Only caller shared.cs:1351196 calls it in shutdown Method_10 after save-idle wait (_IS_SAVE_IN_PROGRESS/_IS_AUTO_SAVE_PENDING) before _SET_RUNNING_SCRIPT_CALLBACK(0). Not PAD::SHUTDOWN_PC_SCRIPTED_CONTROLS."
}
```
