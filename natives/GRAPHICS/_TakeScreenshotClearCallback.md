---
ns: GRAPHICS
aliases: ["_TAG_UNREGISTER_STATE_CALLBACK", "_TAG_WATCH_STOP"]
confidence: rage.tools iter1-medium
---
## _TAKE_SCREENSHOT_CLEAR_CALLBACK

```c
// 0x093061ED44F74207
void _TAKE_SCREENSHOT_CLEAR_CALLBACK();
```

## Research
```json
{
 "rva": "0x044688F0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x044688F0->0x0446d810: cleanup twin of 0xEC0416C84F509BFF on 0x147453b90; unregisters thread callback (+0x1588), clears active flag and frees delegate (14139b390). Called in gamemodes.cs:303586 photomode teardown after _RELEASE_POSTFX. Not TERMINATE_THIS_THREAD."
}
```
