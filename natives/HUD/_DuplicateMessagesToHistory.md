---
ns: HUD
aliases: ["ENABLE_SCRIPTED_TASK_DEBUG", "_ENABLE_SCRIPTED_GAME_MODE"]
confidence: rage.tools estimate low
---
## _DUPLICATE_MESSAGES_TO_HISTORY

```c
// 0x105C32C8D8DF39C0
void _DUPLICATE_MESSAGES_TO_HISTORY();
```

## Research
```json
{
 "rva": "0x044BDD60",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: sets byte *0x149e24dc8=1, the gate of _RECORD_MESSAGE_HISTORY_ENTRY's recorder; gamemodes calls it before subscribing the message delegates. Renamed for order: 0x044BDD60 must sort DontBlock..<x<Ease.. (before the _EMIT_* block)."
}
```
