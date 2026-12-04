---
ns: AUDIO
aliases: ["RELEASE_SCRIPT_AUDIO_BANK", "_SET_AMBIENT_LAW_REPORTS_DISABLED"]
confidence: rage.tools iter1-medium
---
## _SET_AMBIENT_POLICE_REPORTS_DISABLED

```c
// 0x1AED1E50F066E3A8
void _SET_AMBIENT_POLICE_REPORTS_DISABLED();
```

## Research
```json
{
 "rva": "0x04BF8310",
 "calls": 9,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04BF8310/0x04C04130 (0/0): validates script audio context (SharedBy27/SharedBy22) and clears law-report flag 0x14a9fbdd4=0; always called right before AUDIO::CANCEL_ALL_POLICE_REPORTS in bankheistprepacquireexplosives.cs/billionairepickup.cs; not RESET_TREVOR_RAGE."
}
```
