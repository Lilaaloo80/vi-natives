---
ns: LAW
aliases: ["_GET_RECOGNITION_BY_WITNESS_OF_PED_OUTFIT"]
confidence: verified-descriptive
---
## _GET_RECOGNITION_BY_LAW_OF_PED_WITH_OUTFIT

```c
// 0x10C356DB91BC37FE
int _GET_RECOGNITION_BY_LAW_OF_PED_WITH_OUTFIT(Ped ped, int outfitHandle, Hash lawFaction, BOOL incidentActive, Any unused, BOOL p5, BOOL p6);
```

Tells whether the law would recognise a ped dressed in a given outfit. Returns 3 when the recognition score of that outfit reaches the threshold, otherwise 1.

### Behaviour

The native looks up the law record of the ped. Without a record (invalid ped), or when the low 16 bits of `outfitHandle` are `0xFFFF`, it returns 1 immediately. Otherwise it builds a record from the 16-bit outfit handle, scores it for the given law faction and returns 3 when the score is at least 0.5, else 1.

Vanilla scripts pass the handle given by `GetHandleOfPerscharOutfit(character, outfitHash)` (the handle of a character's outfit collection) and `IsLawIncidentActive(ped, 0, 0)`, then test the result `== 3`.

### Observed

With the player ped, the handle of the active outfit, faction 0 and no incident, the call returns 1. The value 3 was never observed: it needs a crime the law has witnessed.

### Faction

Pass `0` to use the default faction of the ped's law record.

## Parameters
* **ped**: The ped whose law record is used, usually the player ped.
* **outfitHandle**: Handle of the outfit to score, as returned by GetHandleOfPerscharOutfit. Only its low 16 bits are used; 0xFFFF means no outfit and returns 1.
* **lawFaction**: Law faction hash. 0 selects the default faction of the ped's law record.
* **incidentActive**: Whether a law incident is active for the ped, usually the result of IsLawIncidentActive.
* **unused**: Not read by the native; scripts pass 0.
* **p5**: Unknown flag passed down to the recognition search. Scripts pass 1 or 0.
* **p6**: Unknown flag passed down to the recognition search. Scripts pass 0 or 1.

## Return value
3 when the outfit is recognised (score of at least 0.5), otherwise 1.

## Examples
Check whether the player's current outfit is recognised by the law

```lua
local ped = PlayerPedId()
local character = GetPlayerCharacterHash(GetPlayerIndex())
local outfit = GetHandleOfPerscharOutfit(character, GetActivePerscharOutfitHash(character, 0))
local incident = IsLawIncidentActive(ped, 0, 0)
local state = GetRecognitionByLawOfPedWithOutfit(ped, outfit, 0, incident, 0, true, false)
print(('outfit handle %d, incident %s, recognition %d'):format(outfit, tostring(incident), state))
```

## Research
```json
{
 "rva": "0x03E87490",
 "calls": 4,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "ped law record (0 faction = default at +0xcc00) scores a record built from the id (16-bit) via 14236d3b0; returns 3 when score >= 0.5 else 1. Scripts pass _GET_HANDLE_OF_PERSCHAR_OUTFIT and IS_LAW_INCIDENT_ACTIVE, test == 3. Placed after 0x6D33. | third blind reading agrees: _GET_RECOGNITION_STATUS_OF_PED_BY_LAW"
}
```
