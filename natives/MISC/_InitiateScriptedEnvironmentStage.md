---
ns: MISC
aliases: ["_INIT_MISSION_SETTING"]
confidence: rage.tools estimate low
---
## _INITIATE_SCRIPTED_ENVIRONMENT_STAGE

```c
// 0x9E1672BF38BA217A
void _INITIATE_SCRIPTED_ENVIRONMENT_STAGE(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E82630",
 "calls": 60,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: env-preset singleton (_REQUEST_ENVIRONMENT_PRESET/SET_SNOW), current script's entry: if +0xc != hash, finds that stage, stores it and applies with mode (143348fd0). Hashes introcs/outro/phonecall. Order IMMEDIATELY_..<x<INSERT_.."
}
```
