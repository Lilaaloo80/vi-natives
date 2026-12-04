---
ns: LAW
aliases: ["_GET_RESPONDING_LAW_GROUP_STATE"]
confidence: verified-descriptive
---
## _GET_RECOGNITION_STATE_FOR_PED_APPEARANCE

```c
// 0x13862361F7FDA81F
int _GET_RECOGNITION_STATE_FOR_PED_APPEARANCE(Ped ped, int lawFaction, BOOL incidentActive, BOOL unused, BOOL p4, BOOL p5);
```

Tells whether the law currently recognises a ped by its appearance. Returns 3 when the recognition score reaches the threshold, otherwise 1.

### Behaviour

The native reads the law record of the ped and searches the law's recognition data for that ped at the current game time. It returns 3 when the score found is at least 0.5, and 1 when nothing is found, the score is lower, or the ped has no law record.

Vanilla scripts pass `IsLawIncidentActive(ped, 0, 0)` as the incident flag and compare the result with 3, or with 3 or 2, to decide that the player is recognised. This native never returns 2 itself.

### Observed

With the player ped, no wanted incident and any combination of the flags, the call returns 1. The value 3 was never observed: it needs a crime the law has witnessed.

### Faction

Pass `0` to use the default faction of the ped's law record. Passing the hash returned by `GetLawFactionOfPed` or the text `law` gave the same result in the test.

### Related

The same arguments are taken by the identity and vehicle variants of this recognition check.

## Parameters
* **ped**: The ped whose appearance is checked, usually the player ped.
* **lawFaction**: Law faction hash. 0 selects the default faction of the ped's law record.
* **incidentActive**: Whether a law incident is active for the ped, usually the result of IsLawIncidentActive.
* **unused**: Not read by the native; scripts pass 0 or the incident flag again.
* **p4**: Unknown flag passed down to the recognition search. Scripts pass 1 or 0.
* **p5**: Unknown flag passed down to the recognition search. Scripts pass 1 or 0.

## Return value
3 when the law recognises the ped (score of at least 0.5), otherwise 1.

## Examples
Check whether the law currently recognises the player

```lua
local ped = PlayerPedId()
local incident = IsLawIncidentActive(ped, 0, 0)
local state = GetRecognitionStateForPedAppearance(ped, 0, incident, false, true, true)
print(('incident %s, appearance recognition %d'):format(tostring(incident), state))
```

## Research
```json
{
 "rva": "0x03E871C0",
 "calls": 38,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "ped law component (default faction +0xcc00 when 0) -> search 142dc4350 for the ped's entity with game time; returns 3 when the found score >= 0.5 else 1; scripts pass IS_LAW_INCIDENT_ACTIVE and test 3/2 (recognised).",
 "estimate": "LAW::_GET_RESPONDING_LAW_GROUP_STATE",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: (ped, faction or jurisdiction hash, incidentActive, unused, bool, bool) -> 1 or 3: ped law component 144f68b80 (default jurisdiction +0xcc00), 142dc4350 search with game time, 3 when the found score >= threshold; callers test != 1; sibling of 0xB436/0x030E (1410aa230, 142dc4940); the model estimate's counts do not match the 1/3 return"
}
```
