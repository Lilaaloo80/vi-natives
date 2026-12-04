---
ns: MISC
aliases: ["SCENARIO_SYSTEM_IS_ACTIVE", "_REQUEST_SAVE"]
confidence: rage.tools r1-medium
---
## _REQUEST_SCRIPT_SAVE

```c
// 0xC558FB942845F764
BOOL _REQUEST_SCRIPT_SAVE();
```

## Return value

## Research
```json
{
 "rva": "0x04461180",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "If no save is pending, game state +0x410==1 and flag 149df77c0 clear, initialises savegame op 1478b2680 and queues it; returns queued. RequestSave broke ScenarioTypeForPed<x<ScriptWithNameHashAsync; the third blind reading's name fits."
}
```
