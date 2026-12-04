---
ns: STATS
aliases: ["_STAT_UPDATE_RECORD", "_STAT_RECORD_TABLE_GAME_UPDATE"]
confidence: rage.tools estimate low
---
## _STAT_RACE_FINISHED

```c
// 0xDF17B6D96DBA3049
void _STAT_RACE_FINISHED(Hash p0, int p1, int p2, int p3, float p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x044646E0",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: posts (int,byte,int,int,float) via 1433308c0; 0x9EDAAB12 checkpoint/race base Method_39 passes (id, medal tier from result, position, 0 or value, f_2F8); sorts PoolSolo..RecordVehicleRaceEvent."
}
```
