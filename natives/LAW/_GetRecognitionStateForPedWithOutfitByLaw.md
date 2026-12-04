---
ns: LAW
aliases: ["_GET_RECOGNITION_BY_LAW_OF_PED_OUTFIT"]
confidence: verified-medium
---
## _GET_RECOGNITION_STATE_FOR_PED_WITH_OUTFIT_BY_LAW

```c
// 0x6D33F1CC8C1FB6A6
int _GET_RECOGNITION_STATE_FOR_PED_WITH_OUTFIT_BY_LAW(Ped ped, int outfitCollection, int lawFaction, BOOL incidentActive, Any p4, BOOL p5, BOOL p6);
```

Tells whether a law faction would recognise a ped from an outfit collection: returns 3 when the faction's knowledge of that ped matches the outfit well enough (score of 0.5 or more), 1 otherwise.

### Arguments

`outfitCollection` is a collection from `_REQUEST_OUTFIT_COLLECTION`, filled for example with `_COPY_APPEARANCE_OF_PED_TO_OUTFIT_COLLECTION`; it stays the caller's and must still be released with `_RELEASE_OUTFIT_COLLECTION`. `lawFaction` is a faction hash such as `joaat('law')`; 0 uses the faction of the ped's current law jurisdiction. Game scripts pass `IS_LAW_INCIDENT_ACTIVE(ped, 0, 0)` as `incidentActive`: when true, the faction's own incident record is also compared with the outfit.

### Result

Only two values come back: 1 (not recognised) and 3 (recognised, matching the 3 that `_GET_RECOGNITION_STATE_FOR_PED_APPEARANCE` returns). The result is 1 when the ped is null, when the collection is not valid, when the ped has no law data, and when no knowledge record of the faction scores 0.5 or more against the outfit. The records are only filled in once the law has witnessed the ped in a crime, so a player the law knows nothing about always gets 1.

Scripts use it to learn whether a piece of clothing changes how the law sees the player: they compare the result before and after `_REMOVE_OUTFIT_COLLECTION_ITEM` / `_INSERT_OUTFIT_COLLECTION_ITEM` on a copy of the player's outfit.

### Flags

`p4` is ignored. `p5` and `p6` are passed on to the record lookup: `p5` makes it search the records held by the ped itself in addition to the faction's, and `p6` is forwarded as a lookup option. Scripts pass `(0, 1, 0)` or `(0, 0, 1)`.

## Parameters
* **ped**: The ped whose recognition is checked, usually the player.
* **outfitCollection**: Handle of an outfit collection describing the clothes to test.
* **lawFaction**: Hash of the law faction doing the recognising, for example joaat('law'); 0 for the faction of the ped's current jurisdiction.
* **incidentActive**: Whether a law incident is active for the ped, from IS_LAW_INCIDENT_ACTIVE; when true the faction's incident record is compared too.
* **p4**: Not used.
* **p5**: When true, the records held by the ped itself are searched as well.
* **p6**: Option forwarded to the record lookup.

## Return value
3 when the faction recognises the ped in this outfit, 1 otherwise.

## Examples
Check whether the law recognises the player's current outfit

```lua
local ped = PlayerPedId()
local outfit = RequestOutfitCollection()
CopyAppearanceOfPedToOutfitCollection(ped, outfit)
local incident = IsLawIncidentActive(ped, 0, 0)
local state = GetRecognitionStateForPedWithOutfitByLaw(ped, outfit, 'law', incident, 0, true, false)
print(state == 3 and 'The law recognises this outfit' or 'The law does not recognise this outfit')
ReleaseOutfitCollection(outfit)
```

## Research
```json
{
 "rva": "0x03E873D0",
 "calls": 6,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "builds a query from an outfit collection (1430212c0) and scores it in the ped's law component (14236d300 -> 142dc4590): 3 when >= 0.5 else 1; gamemodes compares the state before/after _REMOVE_OUTFIT_COLLECTION_ITEM.",
 "estimate": "LAW::_GET_RECOGNITION_BY_LAW_OF_PED_OUTFIT",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: 8 cells (ped, int, outfit collection, int, IS_LAW_INCIDENT_ACTIVE, ...) -> enum via 143eb0210/14236d300; script releases the collection with _RELEASE_OUTFIT_COLLECTION and treats 3 as a special value; pair of 10C3"
}
```
