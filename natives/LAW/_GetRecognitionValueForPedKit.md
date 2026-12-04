---
ns: LAW
aliases: ["_GET_RECOGNITION_OF_KIT_BY_LAW"]
confidence: verified-medium
---
## _GET_RECOGNITION_VALUE_FOR_PED_KIT

```c
// 0xC89881405AB31556
float _GET_RECOGNITION_VALUE_FOR_PED_KIT(Ped ped, int kit, int lawFaction, BOOL incidentActive, BOOL p4, BOOL p5, BOOL p6);
```

Returns how well a law faction recognises a ped by one clothing kit, as a value from 0 to 1; 0 when the faction has no record of that kit on that ped.

### Arguments

`kit` is a kit hash (a clothing item such as the tank top `0x18CD978D`); a kit the game does not know gives 0. `lawFaction` is a faction hash such as `joaat('law')`; 0 uses the faction of the ped's current law jurisdiction. Game scripts pass `IS_LAW_INCIDENT_ACTIVE(ped, 0, 0)` as `incidentActive`: when true the faction's own incident record is also considered. `p4` is ignored.

### Result

The value is the highest score found over the faction's knowledge records of the ped (the incident record when `incidentActive`, the records held by the ped itself and a linked record). The records only exist once the law has witnessed the ped in a crime, so a player the law knows nothing about gets 0.0 for every kit, worn or not.

Scripts use it as a test: a value above 0 means the faction has noted that kit on the ped. One script loops over the kits an outfit expands to (`IncludedKit[]`) and returns true as soon as any of them is above 0.

### Flags

`p5` and `p6` are passed on to the record lookup, as in `_GET_RECOGNITION_STATE_FOR_PED_WITH_OUTFIT_BY_LAW`; scripts pass `(0, 1)`.

## Parameters
* **ped**: The ped whose kit is checked, usually the player.
* **kit**: Hash of the clothing kit to look up.
* **lawFaction**: Hash of the law faction doing the recognising, for example joaat('law'); 0 for the faction of the ped's current jurisdiction.
* **incidentActive**: Whether a law incident is active for the ped, from IS_LAW_INCIDENT_ACTIVE; when true the faction's incident record is considered too.
* **p4**: Not used.
* **p5**: Option forwarded to the record lookup.
* **p6**: Option forwarded to the record lookup.

## Return value
A value from 0.0 to 1.0: how strongly the faction recognises the ped by this kit; 0.0 when it has no record.

## Examples
Read how well the law knows the player's tank top

```lua
local ped = PlayerPedId()
local tankTop = 0x18CD978D
local incident = IsLawIncidentActive(ped, 0, 0)
local value = GetRecognitionValueForPedKit(ped, tankTop, 0, incident, true, false, true)
print(('The law knows this kit at %.2f'):format(value))
```

## Research
```json
{
 "rva": "0x03E87550",
 "calls": 2,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "ped law component, checks the kit exists (DoesKitExist helper) and returns the recognition float from 142dc4720 (0 when absent); shared.cs loops IncludedKit[] and returns true when any value > 0.",
 "estimate": "LAW::_GET_RECOGNITION_OF_KIT_BY_LAW",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: (ped, kitHash, lawFaction or 0 for the default at +0xcc00, bool IS_LAW_INCIDENT_ACTIVE, unused, bool, bool) -> float: core 143eb0070 takes ped law component FUN_14053c150, checks the kit in table DAT_14ab566c0 (via model +0x60), then 142dc4720 returns the max of a 0..1 value over up to three law knowledge records (faction slot 140081740, owner, ECS +0x9c); shared func_3DBFAA expand"
}
```
